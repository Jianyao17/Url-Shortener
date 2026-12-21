# Domain Model & ERD — Final Draft

> Status: **Draft v1**
> Tanggal: 2026-12-21
> Basis: [`decisions.md`](./decisions.md), [`feature-scope/00-README.md`](./feature-scope/00-README.md), [`api-contract.md`](./api-contract.md)
> Pengganti: rekonsiliasi skema repo vs brainstorm (P0-13).

---

## 1. Konvensi

| Aspek | Keputusan |
|---|---|
| Nama entity/property C# | `PascalCase` |
| Nama tabel/kolom Postgres | `snake_case`, tabel plural |
| Implementasi EF | `UseSnakeCaseNamingConvention()`; regenerasi migrasi |
| Primary key umum | `Guid` → `uuid` |
| `ShortUrlClick.Id` | `long` → `bigint GENERATED ALWAYS AS IDENTITY` |
| Timestamp | `timestamptz`, disimpan UTC |
| Soft delete | kolom `deleted_at timestamptz NULL` + global query filter |
| Hard delete | setelah 90 hari (`PD-06`), cascade ke changes/clicks |
| Short code uniqueness | **global unique** (tanpa filtered index, tanpa tombstone) |
| Nama tabel Identity | tanpa prefix `AspNet` (sudah ada di repo) |

Konsekuensi global unique tanpa tombstone: kode tetap unik selama row `short_urls` ada (termasuk soft-deleted), tetapi setelah hard delete kode secara teknis bisa dipakai lagi. Ini diterima sebagai tradeoff; requirement reuse di feature-scope disesuaikan.

---

## 2. Diagram relasi

```mermaid
erDiagram
    users ||--o{ short_urls : owns
    users ||--o{ short_url_changes : performs
    users ||--o{ short_url_clicks : owns
    users ||--o{ user_usage_counters : has
    users ||--o{ refresh_tokens : has
    short_urls ||--o{ short_url_changes : has
    short_urls ||--o{ short_url_clicks : receives
    short_urls ||--o{ short_url_daily_stats : aggregates
    short_urls ||--o{ short_url_monthly_stats : aggregates
```

---

## 3. Tabel inti

### 3.1 `users`

Mengikuti skema ASP.NET Identity yang sudah ada, ditambah kolom domain.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `uuid` PK | |
| `email` | `varchar(256)` unique | dari Identity |
| `display_name` | `varchar(100)` null | preferensi profil (`08-settings-profile.md`) |
| `time_zone_id` | `varchar(64)` null | default aplikasi `Asia/Jakarta` (`PD-04`) |
| `plan_type` | `varchar(20)` / enum | `Free` / `Premium` (`PD-09`) |
| `created_at` | `timestamptz` | |
| `deleted_at` | `timestamptz` null | belum dipakai di MVP (hapus akun Deferred) |

Role tetap lewat tabel Identity (`roles`, `user_roles`), bukan kolom di `users`. **Owner bukan role**; owner ditentukan oleh `user_id` pada resource.

### 3.2 `short_urls`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `uuid` PK | |
| `user_id` | `uuid` FK → `users.id` | pemilik; semua query difilter ke user login |
| `short_code` | `varchar(64)` NOT NULL | unique global; disimpan lowercase |
| `original_url` | `varchar(1024)` NOT NULL | destination |
| `is_active` | `boolean` NOT NULL default true | |
| `created_at` | `timestamptz` NOT NULL | |
| `updated_at` | `timestamptz` NOT NULL | di-set otomatis saat update |
| `deleted_at` | `timestamptz` NULL | soft delete |

Index:

- `ux_short_urls_short_code` UNIQUE (`short_code`) — global, termasuk soft-deleted.
- `ix_short_urls_user_id_deleted_at` (`user_id`, `deleted_at`).
- `ix_short_urls_is_active` (`is_active`) atau index parsial sesuai query list/redirect.

Aturan:

- Aktif = `is_active = true AND deleted_at IS NULL` (`PD-03`).
- Nonaktif tetap memakai kuota total, tidak memakai kuota aktif.
- Soft delete membebaskan kuota aktif + total.
- Short code immutable (`PD-08`).

### 3.3 `short_url_changes`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `uuid` PK | |
| `user_id` | `uuid` FK → `users.id` | user yang melakukan edit |
| `short_url_id` | `uuid` FK → `short_urls.id` | cascade hard delete |
| `original_url_before` | `varchar(1024)` NULL | |
| `original_url_after` | `varchar(1024)` NULL | |
| `created_at` | `timestamptz` NOT NULL | |
| `deleted_at` | `timestamptz` NULL | cascade soft delete dari `short_urls` (`PD-06`) |

Tidak ada kolom short code before/after: short code immutable (`PD-08`), riwayat hanya menyimpan perubahan destination URL.

Index: `ix_short_url_changes_short_url_id_created_at` (`short_url_id`, `created_at`).

### 3.4 `short_url_clicks`

Hypertable TimescaleDB, append-only, volume tinggi.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `bigint` IDENTITY | `long` di C#; bukan `Guid` |
| `clicked_at` | `timestamptz` NOT NULL | kolom partisi hypertable |
| `short_url_id` | `uuid` FK → `short_urls.id` | |
| `user_id` | `uuid` FK → `users.id` | denormalisasi pemilik URL; mempermudah analytics per akun |
| `reference_at` | `timestamptz` NOT NULL | snapshot `short_urls.updated_at` saat klik (`P4-15`) |
| `ip_hash` | `varchar(32)` NULL | HMAC-SHA256(IP, secret) dipotong 32 hex; **bukan IP mentah** (`PD-07`) |
| `user_agent` | `text` NULL | mentah; retensi ikut raw clicks 90 hari |
| `referrer` | `text` NULL | |
| `device_type` | `varchar(32)` NULL | hasil parsing UA (desktop/mobile/tablet/bot) |
| `browser` | `varchar(64)` NULL | hasil parsing UA |
| `os` | `varchar(64)` NULL | hasil parsing UA |
| `country` | `varchar(2)` NULL | ISO country code |
| `city` | `varchar(128)` NULL | level kota |
| `latitude` | `double precision` NULL | dibulatkan 2 desimal (±1 km) |
| `longitude` | `double precision` NULL | dibulatkan 2 desimal |
| `deleted_at` | `timestamptz` NULL | cascade soft delete dari `short_urls` (`PD-06`) |

Primary key & Timescale:

- PK komposit `(id, clicked_at)` — hypertable mensyaratkan unique/PK menyertakan kolom partisi `clicked_at`.
- Hypertable: `create_hypertable('short_url_clicks', 'clicked_at')`.
- Chunk interval awal disarankan 7 hari; compression setelah data dingin; raw retention 90 hari.
- Rename `IpAddress` repo menjadi `ip_hash` dan tambahkan kolom `referrer`/`device_type`/`browser`/`os`/`user_id` saat implementasi skema final.

Index:

- `ix_short_url_clicks_short_url_id_clicked_at` (`short_url_id`, `clicked_at`).
- `ix_short_url_clicks_user_id_clicked_at` (`user_id`, `clicked_at`).
- `ix_short_url_clicks_country`, `ix_short_url_clicks_city`.
- `ix_short_url_clicks_latitude_longitude`.

Catatan performa: cascade soft delete ke clicks adalah `UPDATE` banyak row; lakukan batch/background bila volume besar. Restore mengosongkan `deleted_at` di `short_urls`, `short_url_changes`, dan `short_url_clicks`.

### 3.5 `user_usage_counters`

Counter generik untuk limit pemakaian per user per periode (`PD-04`, `PD-09`). Tidak terikat hanya pada edit; metric lain bisa ditambah tanpa migrasi skema.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `user_id` | `uuid` FK → `users.id` | |
| `metric` | `varchar(64)` NOT NULL | nama counter, mis. `url_edit`, `url_create`, `custom_slug_create`, `api_call` |
| `period_start` | `date` NOT NULL | awal periode dalam timezone acuan user; untuk bulanan = tanggal 1 bulan tersebut |
| `value` | `bigint` NOT NULL default 0 | nilai counter |
| `updated_at` | `timestamptz` NOT NULL | |

PK komposit `(user_id, metric, period_start)`. Increment dilakukan dalam transaksi dengan row lock (`SELECT ... FOR UPDATE`) agar dua request bersamaan tidak lolos limit.

Contoh pemakaian:

| metric | period_start | Limit dari config |
|---|---|---|
| `url_edit` | `2026-12-01` | `EditsPerMonth` per plan (`PD-04`) |
| `url_create` | `2026-12-01` | bila nanti ada limit create per bulan |
| `api_call` | `2026-12-21` | bila nanti ada kuota API harian |

`metric` dan periodenya dipetakan lewat konfigurasi plan/policy (`PD-09`); menambah jenis limit baru cukup menambah metric + config, bukan tabel baru.

### 3.6 `refresh_tokens`

Detail masa berlaku/rotasi masih `Q-08`, struktur minimal:

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `uuid` PK | |
| `user_id` | `uuid` FK → `users.id` | |
| `token_hash` | `varchar(64)` NOT NULL | hash token; token mentah tidak disimpan |
| `family_id` | `uuid` NOT NULL | untuk reuse detection |
| `expires_at` | `timestamptz` NOT NULL | |
| `created_at` | `timestamptz` NOT NULL | |
| `revoked_at` | `timestamptz` NULL | |
| `replaced_by_token_id` | `uuid` NULL | rotasi |

Index: `ix_refresh_tokens_user_id`, `ix_refresh_tokens_token_hash` unique, `ix_refresh_tokens_family_id`.

### 3.7 Agregat analytics — Timescale continuous aggregate

Rekomendasi: pakai **Timescale continuous aggregate (CAGG)** di atas hypertable `short_url_clicks`, bukan tabel agregat yang di-update manual oleh job aplikasi.

Continuous aggregate (view materialized, di-refresh otomatis oleh Timescale):

- `short_url_daily_stats`: bucket harian (`time_bucket('1 day', clicked_at)`), `short_url_id`, `user_id`, `clicks` (`count(*)`).
- `short_url_monthly_stats`: bucket bulanan (`time_bucket('1 month', clicked_at)`), `short_url_id`, `user_id`, `clicks`.
- Breakdown harian per dimensi (CAGG terpisah agar cardinality terkendali):
  - `short_url_daily_country_stats`: bucket, `short_url_id`, `user_id`, `country`, `clicks`.
  - `short_url_daily_device_stats`: bucket, `short_url_id`, `user_id`, `device_type`, `clicks`.
  - `short_url_daily_referrer_stats`: bucket, `short_url_id`, `user_id`, `referrer`, `clicks` (referrer bisa dinormalisasi ke host/path agar cardinality tidak meledak).
  - `short_url_daily_geo_stats`: bucket, `short_url_id`, `user_id`, `country`, `city`, `latitude`, `longitude`, `clicks`.
- Refresh policy: `add_continuous_aggregate_policy` dengan `start_offset` mencakup data mentah (mis. 90 hari), `end_offset` mis. 1 jam, `schedule_interval` mis. 15–60 menit.
- Retention: raw `short_url_clicks` 90 hari; CAGG harian 2 tahun; CAGG bulanan permanent (`PD-07`).
- Query API memakai CAGG; jika butuh data beberapa menit terakhir bisa mengaktifkan real-time aggregation atau menerima refresh lag.

Alasan memilih CAGG:

- Timescale sudah dipakai; tidak perlu job agregasi aplikasi sendiri.
- Refresh inkremental dan retention policy ditangani Timescale.
- Query analytics konsisten dengan data mentah.

Tradeoff: perubahan definisi CAGG butuh drop/recreate; dimensi baru = CAGG baru; high-cardinality seperti `referrer` perlu normalisasi. Jika nanti butuh kombinasi dimensi bebas atau backfill kompleks, tabel agregat biasa + job bisa ditambahkan terpisah tanpa mengubah kontrak API.

---

## 4. Soft delete & restore

- `ShortUrl` soft delete → set `deleted_at` pada `short_urls`, cascade ke `short_url_changes` dan `short_url_clicks`.
- Global query filter menyembunyikan data terhapus; endpoint list `status=deleted` dan restore membuka filter secara eksplisit untuk owner.
- Restore → clear `deleted_at` di ketiganya, cek kuota aktif, invalidasi cache short code.
- Hard delete job harian → hapus permanen `short_urls` + changes + clicks setelah 90 hari, bersihkan cache.
- Retensi raw clicks 90 hari bisa lebih pendek dari masa restore; klik yang sudah terhapus retensi tidak ikut kembali.

---

## 5. Keputusan rekonsiliasi (P0-13)

| Isu | Keputusan |
|---|---|
| `ShortUrlClick.Id` | `long` → `bigint GENERATED ALWAYS AS IDENTITY`; PK komposit `(id, clicked_at)` untuk hypertable |
| `ShortUrlClick.UserId` | Ditambahkan sebagai denormalisasi pemilik; index `(user_id, clicked_at)` |
| `DeletedAt` di changes/clicks | Ditambahkan, konsisten dengan `PD-06` |
| Naming | C# `PascalCase`, DB `snake_case`; jangan campur |
| `ShortCode` unique | Global unique tanpa filtered index; tanpa tombstone; reuse setelah hard delete diterima |
| `ShortUrlChange` tanpa kolom short code | Hanya `original_url_before`/`original_url_after`; short code immutable (`PD-08`) |
| `ip_address` → `ip_hash` | Simpan hash HMAC terpotong, bukan IP mentah (`PD-07`) |
| Field analytics | Tambah `user_id`, `referrer`, `device_type`, `browser`, `os` pada click |
| Counter limit | `user_usage_counters` generik `(user_id, metric, period_start)` menggantikan `UserMonthlyUsage` |
| Agregat analytics | Timescale continuous aggregate, bukan tabel manual |
| ADR | Tidak dibuat; keputusan dicatat di dokumen ini dan `decisions.md` |

---

## 6. Catatan terbuka

- `Q-08`: masa berlaku access/refresh token dan token email.
- Hapus akun mandiri dan role admin/abuse masih Deferred.
- Definisi persis `referrer` normalization dan daftar metric counter tambahan ditentukan saat implementasi fitur.
