# Pre-Development Plan — URL Shortener

> Tujuan: menyelesaikan semua fondasi yang **memblokir** pekerjaan fitur, dengan urutan yang dependency-safe, supaya fitur bisa dikerjakan cepat tanpa rework besar.
>
> Basis: kondisi repo per Des 2026 + hasil brainstorming di [`docs/brainstorming.md`](./brainstorming.md).
>
> Estimasi adalah estimasi solo developer dan bisa diparalelkan antara backend/frontend.

---

## 0. Ringkasan Urutan Eksekusi

```text
Fase 0  Keputusan produk & kontrak        (1–2 hari)
   ↓
Fase 1  Repo hygiene & DX                 (1–2 hari)
   ↓
Fase 2  Database & persistence baseline   (2–3 hari)
   ↓
Fase 3  Backend platform hardening        (3–5 hari)
   ↓
Fase 4  Domain core & redirect/analytics  (5–7 hari)
   ↓
Fase 5  Frontend foundation               (3–4 hari)
   ↓
Fase 6  Feature slices                    (mulai fitur)
```

**Critical path:** Fase 0 → 2 → 3 → 4 → 5 → fitur.
**Bisa paralel:** Fase 1 (CI/docs) dengan Fase 0; Fase 5 (UI foundation) dengan Fase 3–4 setelah kontrak API disepakati.

**Gate utama:** jangan mulai halaman/fitur produk sebelum **Fase 0, 2, 3, dan 5 selesai**. Kalau tidak,UI dan API akan saling menunggu dan skema DB akan sering berubah.

---

## 1. Audit Singkat Kondisi Repo

| Area | Sudah ada | Gap yang memblokir |
|---|---|---|
| Backend | .NET 10 Minimal API, Aspire, Postgres, Redis, HybridCache, versioning, Scalar/OpenAPI | Belum ada ProblemDetails/global exception, CORS, rate limit, validasi config, health endpoint dipanggil, Timescale aktif |
| Auth | Identity + JWT custom endpoint (`register`, `login`, `logout`, `me`) | Belum ada refresh token, email confirmation, Google OAuth backend, policy/role, lockout policy final |
| Database | Entities + migrasi + soft delete interceptor + filtered index | Belum ada migrasi dari DB kosong yang teruji, Timescale hypertable, konvensi naming final, rekonsiliasi skema |
| Domain | Shorten + redirect dasar | Belum ada plan Free/Premium, kuota, custom slug, edit/history, ads 15 menit, analytics, retensi 90 hari |
| Frontend | Vue 3 + TS + Vite + Pinia + Router + Vitest, token/theme, komponen UI awal, chart | Belum ada API client auth lengkap, guard, form validation standard, modal/toast/pagination, E2E, wiring API |
| Engineering | — | Belum ada README, test project backend, CI, `.editorconfig`, central package management, seed data |

---

## 2. Fase 0 — Keputusan Produk & Kontrak (P0)

> Output: dokumen keputusan + kontrak API + ERD final. Tanpa ini, fitur akan bolak-balik.

### 0.1 Tutup keputusan produk yang masih ambigu

> ✅ **Selesai** — keputusan dicatat di [`docs/decisions.md`](./decisions.md) (PD-01 s/d PD-09).

- [x] **P0-01 — Identitas visitor untuk iklan 15 menit.**
  Keputusan: signed cookie `visitor_id` + Redis, fallback hash IP+UA; fixed window 15 menit per `(visitor, shortUrl)`; klik ulang tidak memperpanjang; `HEAD`/bot redirect langsung tanpa iklan/klik. → **PD-01**
- [x] **P0-02 — Konflik 301 vs analytics.**
  Keputusan: Premium `301` + `Cache-Control: public, max-age=300, must-revalidate`; analytics approximate/undercount diterima. Free tetap `302`. → **PD-02**
- [x] **P0-03 — Arti “edit short URL”.**
  Keputusan: short code **immutable**; Premium hanya bisa edit destination URL; perubahan dicatat di `ShortUrlChange`; ganti slug ditunda sebagai fitur alias. → **PD-08**
- [x] **P0-04 — Kuota “URL aktif”.**
  Keputusan: aktif = `is_active = true AND deleted_at IS NULL`; nonaktif membebaskan slot active tapi memakai total; soft delete membebaskan keduanya; restore over-quota ditolak `409`; downgrade memakai grandfathering + grace period 30 hari tanpa auto-deactivate. → **PD-03**
- [x] **P0-05 — Limit edit 10x/bulan.**
  Keputusan: total per akun; timezone default `Asia/Jakarta`; hanya edit konten yang berhasil dihitung; restore/toggle/gagal validasi tidak dihitung; pakai counter generik `user_usage_counters` (metric `url_edit`). → **PD-04**
- [x] **P0-06 — Aturan custom slug.**
  Keputusan: 4–32 karakter, lowercase `[a-z0-9-]`, awal/akhir alfanumerik, tanpa `--`, case-insensitive unique, reserved words + profanity denylist dari config. → **PD-05**
- [x] **P0-07 — Retensi & restore.**
  Keputusan: soft delete cascade ke changes/clicks; restore hanya owner dan ikut mengembalikan changes/clicks; setelah 90 hari hard delete semuanya; job harian. → **PD-06**
- [x] **P0-08 — Privasi analytics.**
  Keputusan: IP di-HMAC (bukan mentah), GeoIP level kota + koordinat dibulatkan; raw clicks 90 hari, daily aggregates 2 tahun, monthly permanent; retensi analytics per plan; consent untuk ads/marketing. → **PD-07**

### 0.2 Kontrak API v1

> ✅ **Selesai** — detail di [`docs/api-contract.md`](./api-contract.md).

- [x] **P0-09 — Definisikan resource & endpoint draft:**
  Resource utama memakai **`/api/v1/short-urls`**. Endpoint mencakup auth (register/login/refresh/logout/me/verifikasi email/reset password/Google OAuth), short URLs (create/list/detail/edit/delete/restore/activate/deactivate/changes), analytics (summary/timeseries/breakdown/heatmap), settings/profile, serta public `GET /{shortCode}` dan `GET /ads/{shortCode}`. Alur iklan: `GET /{shortCode}` → `302 /ads/{shortCode}` → tombol lanjut ke `GET /{shortCode}` → `302` destination + catat klik. → **`docs/api-contract.md` §2**
- [x] **P0-10 — Standarkan format error** (`ProblemDetails` + `code` stabil), pagination, sorting, filter, dan idempotency untuk create.
  Error memakai RFC 9457 (`type: about:blank` default + `code` stabil + `errors` + `traceId`), pagination `page/pageSize` + envelope, sorting/filter whitelist, create memakai header `Idempotency-Key`. → **`docs/api-contract.md` §3–§5**
- [x] **P0-11 — Definisikan auth flow final:** access token + refresh token? email confirmation? Google OAuth? logout/revocation?
  Access token JWT pendek (15 menit), refresh token opaque dirotasi + disimpan hash + cookie `HttpOnly`; reuse token mencabut semua sesi; logout mencabut refresh token; email confirmation + reset password via email single-use; Google OAuth memakai ID token flow; reset password mencabut semua refresh token. → **`docs/api-contract.md` §2.1**
- [x] **P0-12 — Definisikan status code & response redirect** untuk: tidak ditemukan, nonaktif, deleted, expired, plan free/premium, dan bot.
  Matriks status/header/iklan/click ada di kontrak: Premium `301` + cache 300s; Free `302 no-store`; bot/`HEAD` redirect langsung tanpa iklan/klik; tidak ada `404`; nonaktif/deleted/diblokir/expired `410`; hard-deleted `404`. → **`docs/api-contract.md` §2.5**

### 0.3 ERD

> ✅ **Selesai** — detail di [`docs/domain-model.md`](./domain-model.md). ADR terpisah tidak dibuat; keputusan dicatat di `decisions.md` dan dokumen domain.

- [x] **P0-13 — Rekonsiliasi skema repo vs brainstorm:**
  - `ShortUrlClick.Id` → `long`/`bigint` identity, PK komposit `(id, clicked_at)` untuk hypertable Timescale.
  - `ShortUrlClick.UserId` → ditambahkan (denormalisasi pemilik).
  - `ShortUrlChange`/`ShortUrlClick.DeletedAt` → ditambahkan, cascade soft delete/restore (`PD-06`).
  - Naming → C# `PascalCase`, DB `snake_case` via EF convention.
  - `ShortUrl.ShortCode` → global unique tanpa filtered index dan tanpa tombstone; reuse setelah hard delete diterima.
  - Field click disesuaikan: `ip_hash`, `referrer`, `device_type`, `browser`, `os`.
  → **`docs/domain-model.md`**
- [x] **P0-14 — Tentukan target observability:** span/event domain wajib (auth, short URL, redirect, ads, analytics, job, external), metrics, structured log + `traceId`, dan aturan PII (tanpa IP mentah, email, token, URL tujuan lengkap). → **`docs/api-contract.md` §6**

**Definition of Done Fase 0:** `docs/decisions.md` + `docs/api-contract.md` + `docs/domain-model.md` disetujui. Tidak ada pertanyaan “nanti saja” untuk P0-01 s/d P0-08.

---

## 3. Fase 1 — Repo Hygiene & Developer Experience (P0)

> Output: clean clone bisa jalan dengan satu alur yang jelas, dan CI menjaga kualitas.

- [ ] **P1-01 — README root:** prasyarat (.NET 10 SDK, Node 20/22, Aspire CLI, Docker/rootless container), cara menjalankan AppHost, WebAPI, WebApp, migrasi, dan Scalar.
- [ ] **P1-02 — Environment template:** `appsettings.Development.example.json`, `.env.example` frontend (`VITE_API_URL`), dokumentasi user secrets. Pastikan tidak ada secret ter-commit.
- [ ] **P1-03 — Tooling konsisten:** `.editorconfig`, `Directory.Build.props`, `Directory.Packages.props` (central package management), `global.json`, `.nvmrc`, konfigurasi Prettier/ESLint yang sudah ada dirapikan.
- [ ] **P1-04 — Jalankan frontend dari Aspire:** tambahkan `AddViteApp`/`AddNpmApp` ke AppHost (atau dokumentasikan perintah terpisah jika sengaja dipisah).
- [ ] **P1-05 — Test project backend:** `Url-Shortener.WebAPI.UnitTests` dan `Url-Shortener.WebAPI.IntegrationTests` (Testcontainers Postgres/Redis atau Aspire testing). Minimal 1 smoke test.
- [ ] **P1-06 — CI pipeline:** restore, build, unit test, integration test, `npm ci`, lint, type-check, build. Jalankan di PR.
- [ ] **P1-07 — Konvensi kontribusi:** branch naming, Conventional Commits, PR template, checklist review.
- [ ] **P1-08 — Seed data:** role `Admin`/`User`, plan Free/Premium, user demo, short URL demo untuk testing.
- [ ] **P1-09 — Script/dev command:** satu perintah untuk reset DB + migrate + seed; satu perintah untuk test.

**DoD:** clean clone → ikuti README → API & WebApp jalan; CI hijau; test project minimal jalan.

---

## 4. Fase 2 — Database & Persistence Baseline (P0)

> Output: skema final yang bisa dibuat dari nol, aman untuk soft delete, dan siap Timescale.

- [ ] **P2-01 — Migrasi dari database kosong:** hapus/reset DB lalu `dotnet ef database update`; pastikan tidak ada error filtered index seperti sebelumnya (`FixSoftDeleteIndexes`).
- [ ] **P2-02 — Terapkan skema final hasil Fase 0:** tambah/ubah kolom yang kurang (`UserId` di click jika dipilih, tipe Id click, `DeletedAt` konsisten, field GeoIP).
- [ ] **P2-03 — Naming convention final:** pilih `PascalCase` (default EF) atau `snake_case`; jika `snake_case`, pakai `UseSnakeCaseNamingConvention()` dan regenerasi migrasi. Jangan campur.
- [ ] **P2-04 — Unique constraint short code:** global unique atau filtered `WHERE DeletedAt IS NULL`; sesuaikan dengan keputusan “kode yang dihapus tidak dipakai ulang”.
- [ ] **P2-05 — Index final:** `ShortCode`, `UserId`, `ShortUrlId + ClickedAt`, `ReferenceAt`, `Country`, `City`, `Latitude/Longitude`; verifikasi query plan untuk list & analytics.
- [ ] **P2-06 — Soft delete & restore:** pastikan interceptor mengisi `DeletedAt`, query filter bekerja, restore mengosongkan `DeletedAt`, dan hard delete cascade ke changes/clicks.
- [ ] **P2-07 — TimescaleDB:** migrasi `CREATE EXTENSION IF NOT EXISTS timescaledb;` + `create_hypertable('ShortUrlClicks','ClickedAt')`; tentukan chunk interval, compression, dan retention policy.
- [ ] **P2-08 — Concurrency & timestamp:** `UpdatedAt` di-set otomatis saat update; pertimbangkan concurrency token/row version.
- [ ] **P2-09 — Background job framework:** pilih `BackgroundService` sederhana, Quartz, atau Hangfire; siapkan job retensi 90 hari dan agregasi analytics.
- [ ] **P2-10 — Backup/restore lokal:** dokumentasikan cara dump/restore Postgres untuk testing.

**DoD:** DB kosong → migrate sukses; integration test create/update/soft-delete/restore/hard-delete; hypertable terverifikasi; tidak ada model drift (`dotnet ef migrations has-pending-model-changes`).

---

## 5. Fase 3 — Backend Platform Hardening (P0)

> Output: platform API yang aman, konsisten, dan siap diisi fitur.

### Error, validasi, observability
- [ ] **P3-01 — Global exception handler + ProblemDetails** untuk validation, 401/403, 404, 409, 429, 500; jangan bocorkan stack trace di production.
- [ ] **P3-02 — Validasi request konsisten** (FluentValidation atau DataAnnotations + `WithParameterValidation`), pesan error terstruktur.
- [ ] **P3-03 — Structured logging + OTel domain spans** (create URL, redirect, click, login) dan metrics (redirect latency, cache hit ratio, click count).
- [ ] **P3-04 — Panggil `MapDefaultEndpoints()`** untuk `/health` dan `/alive`, plus health check Postgres/Redis.
- [ ] **P3-05 — Config validation** (`ValidateOnStart`) untuk JWT, connection string, Redis, plan limits; fail fast saat config salah.

### Auth & authorization
- [ ] **P3-06 — Selesaikan keputusan auth:** refresh token/rotation, email confirmation, password reset, Google OAuth backend, token revocation.
- [ ] **P3-07 — Claims & policy:** `sub`, `email`, `role`, `plan`; policy `User`, `Admin`, `Premium`; resource ownership (setiap query short URL wajib filter `UserId`).
- [ ] **P3-08 — Lockout/rate limit auth:** batasi login/register, pesan error seragam, audit login gagal.
- [ ] **P3-09 — Logout semantics:** jika JWT stateless, dokumentasikan bahwa logout hanya client-side; jika butuh revocation, siapkan token blacklist/refresh token table.

### Edge/platform
- [ ] **P3-10 — CORS** hanya untuk `app.tron.net` + localhost dev; kredensial sesuai kebutuhan.
- [ ] **P3-11 — Rate limiting:** global, auth, create URL, redirect; bedakan per user/IP; kembalikan 429 + `Retry-After`.
- [ ] **P3-12 — Forwarded headers + HTTPS** untuk deployment di belakang reverse proxy/Cloudflare.
- [ ] **P3-13 — Request limits:** max body size, max URL length (1024), timeout.
- [ ] **P3-14 — Cache abstraction:** interface untuk resolve/invalidate short code; pastikan update/delete/restore menghapus cache.
- [ ] **P3-15 — API docs rapi:** contoh request/response, error schema, auth scheme, grouping per tag.

**DoD:** integration test auth (register/login/me/401/403), rate limit, ProblemDetails, health checks; OTel trace terlihat di Aspire dashboard.

---

## 6. Fase 4 — Domain Core (P0)

> Output: seluruh aturan bisnis inti selesai dan teruji sebelum UI fitur.

### Plan & URL management
- [ ] **P4-01 — Model plan/entitlement:** Free/Premium, limit 20/50, custom slug allowed, ads enabled, redirect status, edit limit.
- [ ] **P4-02 — Short code generator:** Base62/NanoID, panjang final, collision retry, reserved words, case handling.
- [ ] **P4-03 — URL validator/normalizer:** hanya http/https, trim, normalisasi host, tolak `javascript:`, `data:`, IP private/localhost jika relevan, panjang max.
- [ ] **P4-04 — URL reputation pipeline:** Safe Browsing/URLHaus/PhishTank + cache Redis; keputusan sync vs async (blokir create atau quarantine).
- [ ] **P4-05 — Create URL:** random/custom, kuota, ownership, duplicate policy (boleh sama? tolak?).
- [ ] **P4-06 — List/detail:** pagination, search, filter status, sorting; hanya milik user.
- [ ] **P4-07 — Update URL:** field yang boleh diedit, validasi, tulis `ShortUrlChange`, enforce limit 10x/bulan.
- [ ] **P4-08 — Deactivate/delete/restore:** semantics slot kuota, cache invalidation, history tetap ada.
- [ ] **P4-09 — Hard delete job:** 90 hari, cascade changes/clicks, log hasil job.

### Redirect & iklan
- [ ] **P4-10 — Redirect resolver:** lookup cache → DB, cek `IsActive`/`DeletedAt`, 404 untuk invalid.
- [ ] **P4-11 — Status redirect per plan:** 301/302 sesuai keputusan P0-02; siapkan konfigurasi agar bisa diubah tanpa deploy besar.
- [ ] **P4-12 — Ads interstitial free:** halaman Vue/HTML, hitung mundur 15 menit, signed visitor cookie/Redis, redirect setelah countdown, behavior bot/HEAD.
- [ ] **P4-13 — Click logging non-blocking:** jangan memperlambat redirect; queue in-memory/Redis Stream/background channel; fallback jika gagal.
- [ ] **P4-14 — Enrichment klik:** IP, UA parsing (device/browser/OS), GeoIP (country/city/lat/long), referrer; hash/truncate PII sesuai P0-08.
- [ ] **P4-15 — `ReferenceAt`:** isi snapshot `ShortUrl.UpdatedAt` saat klik; pastikan histori edit konsisten.

### Analytics
- [ ] **P4-16 — Agregasi:** query summary, timeseries, breakdown, top URLs; index/Timescale continuous aggregate; dukung `?since=`.
- [ ] **P4-17 — Endpoint analytics:** filter by user, URL, date range; authorization; caching singkat (mis. 10–30 detik).
- [ ] **P4-18 — Heatmap endpoint:** agregasi per country/city/lat-long; siapkan data untuk ECharts geo.
- [ ] **P4-19 — Data retention analytics:** berapa lama klik mentah disimpan; agregat disimpan lebih lama.

**DoD:** test end-to-end Free & Premium: create, quota, redirect, ads, edit limit, delete/restore, analytics; tidak ada kebocoran data antar user.

---

## 7. Fase 5 — Frontend Foundation (P0)

> Output: frontend siap menampung fitur tanpa bikin ulang arsitektur.

- [ ] **P5-01 — API client final:** `VITE_API_URL`, auth header, refresh/401 handling, mapping ProblemDetails ke error UI, abort/timeout.
- [ ] **P5-02 — Auth store & guard:** persist token dengan aman, `me` bootstrap, redirect login, redirect setelah login, role/plan.
- [ ] **P5-03 — Router final:** public/auth/dashboard nested, lazy import, `meta.requiresAuth`, `meta.title`, 404.
- [ ] **P5-04 — Store domain:** `urls.store`, `analytics.store`, `ui.store` (toast/modal), `sidebar.store`; hindari state duplikat.
- [ ] **P5-05 — Form standard:** composable validasi, error per field, submit state, disable double submit.
- [ ] **P5-06 — Komponen yang belum ada:** Modal/Dialog, Dropdown, Badge, Pagination, Toast/Notification, EmptyState, ErrorState, ConfirmDialog, Tooltip.
- [ ] **P5-07 — Audit design token:** hilangkan hardcoded color/radius/shadow; pastikan semua komponen memakai variable dan mendukung `.dark`.
- [ ] **P5-08 — Aksesibilitas dasar:** label input, focus-visible, keyboard nav sidebar/modal, aria untuk dropdown.
- [ ] **P5-09 — Test frontend:** Vitest + Vue Test Utils untuk komponen kritis; Playwright untuk alur login/create/redirect.
- [ ] **P5-10 — Dokumentasi komponen:** halaman/katalog internal atau story sederhana (props, variant, contoh).
- [ ] **P5-11 — Wiring auth pages:** login/register/Google tombol ke API; hapus data dummy.
- [ ] **P5-12 — Layout states:** loading, empty, error, skeleton untuk tabel/chart/metric.

**DoD:** login/register benar-benar bekerja ke API; guard berfungsi; komponen inti punya test; tidak ada halaman fitur yang masih memakai mock.

---

## 8. Fase 6 — Urutan Feature Slices (Setelah Gate)

Kerjakan vertikal per slice: **API → UI → test → telemetry → docs**. Jangan mengerjakan semua UI dulu.

1. **Auth & session** — login, register, Google, logout, `me`, refresh.
2. **URL management** — create (random/custom), list, detail, edit, delete, restore, riwayat perubahan.
3. **Public shorten** — form di landing, hasil short URL, copy, QR (opsional).
4. **Redirect + ads** — halaman interstitial, countdown, aturan plan.
5. **Dashboard overview** — metric cards, line/bar chart, top URLs, recent activity.
6. **Analytics detail** — filter tanggal, breakdown, heatmap.
7. **Settings/profile** — profil, plan, limit usage, keamanan akun.
8. **Admin/abuse** (opsional) — report, blokir domain, audit.

Urutan ini memastikan setiap slice punya backend dan UI yang siap, serta tidak ada fitur yang dibangun di atas auth/redirect yang belum stabil.

---

## 9. Paralelisasi yang Disarankan

| Minggu | Backend | Frontend |
|---|---|---|
| 1 | Fase 0 + Fase 1 | Fase 0 (kontrak) + audit token/komponen |
| 2 | Fase 2 (DB/Timescale) | Fase 5.5–5.7 (komponen & token) |
| 3 | Fase 3 (auth/platform) | Fase 5.1–5.3 (API client, guard, store) |
| 4 | Fase 4.1–4.9 (URL/redirect) | Fase 5.11 (auth wiring) + test |
| 5 | Fase 4.10–4.19 (analytics) | Fase 5.4–5.12 + dashboard shell |
| 6+ | Feature slices | Feature slices |

> Jika solo, kerjakan berurutan; frontend foundation bisa ditunda sampai API auth stabil.

---

## 10. Risiko yang Harus Ditutup Lebih Awal

1. **301 + edit + analytics saling bertentangan.** Putuskan sebelum endpoint redirect.
2. **Iklan 15 menit butuh identitas visitor.** Tanpa keputusan cookie/Redis, fitur free tidak bisa akurat.
3. **Perubahan short code mematikan link lama.** Tentukan sebelum fitur edit.
4. **Skema repo dan brainstorm berbeda.** Rekonsiliasi sebelum menambah fitur analytics.
5. **Timescale belum aktif.** Kalau tidak disiapkan sekarang, query analytics akan lambat dan migrasi nanti mahal.
6. **Tidak ada test/CI.** Fitur cepat akan berubah jadi bug cepat; siapkan minimal integration test.
7. **PII analytics.** IP mentah + GeoIP punya implikasi privasi; tentukan retensi/hash.

---

## 11. Definition of Ready — Boleh Mulai Fitur Jika:

- [ ] Semua keputusan P0-01 s/d P0-08 tertulis dan disetujui.
- [ ] ERD final + migrasi dari DB kosong sukses.
- [ ] Kontrak API v1 + format error disepakati.
- [ ] Auth end-to-end (register/login/me/401) teruji.
- [ ] Rate limit, CORS, ProblemDetails, health check aktif.
- [ ] Frontend API client + guard + auth store bekerja ke API nyata.
- [ ] Komponen UI dasar (modal/toast/pagination/empty/error) tersedia.
- [ ] CI hijau dan test project minimal ada.
- [ ] Seed data untuk Free & Premium tersedia.

Kalau salah satu belum, jangan mulai fitur baru — selesaikan dulu gate-nya.
