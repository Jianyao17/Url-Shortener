# Product & Architecture Decisions

> Status: **Accepted**  
> Tanggal: 2026-12-21  
> Scope: keputusan produk Fase 0.1 (P0-01 s/d P0-08) + catatan fondasi fleksibilitas plan.
>
> Dokumen ini adalah sumber keputusan yang sudah disepakati. Perubahan keputusan harus dicatat sebagai revisi di dokumen ini (tanpa dokumen ADR terpisah).

---

## PD-01 — Visitor identity & iklan 15 menit (P0-01)

**Keputusan:**
- Identitas visitor memakai **signed cookie** `visitor_id` + **Redis**.
- Window bebas iklan adalah **fixed window 15 menit** per `(visitor, shortUrl)`, bukan sliding window.
- Klik ulang dalam window **tidak memperpanjang** window.
- Setelah 15 menit habis, kunjungan berikutnya menampilkan iklan lagi dan memulai window baru.
- **15 menit adalah window bebas iklan untuk kunjungan berikutnya**, bukan lama visitor tertahan di halaman iklan. Halaman iklan menampilkan iklan + tombol lanjut; visitor tidak dipaksa menunggu 15 menit.

**Implementasi:**
- Cookie: `visitor_id` berisi random ID; `HttpOnly`, `Secure`, `SameSite=Lax`, ditandatangani server agar tidak bisa dipalsukan.
- Redis key: `ads:{shortUrlId}:{visitorId}`, TTL 15 menit, di-set saat iklan pertama kali ditampilkan.
- Request berikutnya dalam window → langsung redirect tanpa iklan.
- Request setelah key kedaluwarsa → tampilkan iklan lagi, set key baru.

**Fallback & edge case:**
- Cookie diblokir/private mode: fallback ke key hash(IP + User-Agent + shortUrlId) di Redis dengan TTL 15 menit.
- Jika fallback juga tidak memungkinkan: tampilkan iklan lagi (fail-safe untuk revenue).
- `HEAD` request: langsung kembalikan redirect headers tanpa halaman iklan; tidak dihitung sebagai klik.
- Bot/crawler: deteksi lewat User-Agent; redirect langsung tanpa iklan; tidak dicatat sebagai klik. `robots.txt` disallow `/ads/`.
- Scope window: per `(visitor, shortUrl)`, bukan global semua link.

---

## PD-02 — Premium redirect 301 + Cache-Control (P0-02)

**Keputusan:**
- Free: redirect **302** (temporary).
- Premium: redirect **301** (permanent) dengan `Cache-Control` 5 menit.
- Analytics yang hilang karena browser cache **diterima**; yang penting tetap ada data dari request yang sampai ke server.

**Header yang dipakai:**
```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/tujuan
Cache-Control: public, max-age=300, must-revalidate
```

**Konsekuensi yang diterima:**
- Analytics premium bersifat **approximate/undercount**; hanya request yang tidak terkena cache browser yang tercatat.
- Jika destination diedit, sebagian visitor dapat masih diarahkan ke URL lama sampai cache `max-age` (5 menit) habis.
- Opsi tambahan yang boleh diterapkan nanti: setelah edit, untuk sementara kirim `302` + `Cache-Control: no-store`, lalu kembali ke `301`. Browser yang sudah menyimpan `301` lama tetap bisa memakai URL lama sampai cache-nya habis.
- `no-store` tidak dipakai untuk redirect 301.

---

## PD-03 — Kuota, URL aktif/nonaktif, restore, dan downgrade (P0-04)

**Keputusan:**
- URL aktif = `is_active = true AND deleted_at IS NULL`.
- **Menonaktifkan URL** (`is_active = false`) membebaskan slot **active**, tetapi URL tetap tersimpan dan tidak menghapus histori.
- **Soft delete** membebaskan slot **active** dan **total**.
- **Restore** hanya oleh owner. Jika kuota aktif penuh saat restore, tolak dengan `409 quota_exceeded`; user harus menonaktifkan atau menghapus URL lain dulu.
- **Downgrade Premium → Free** tidak menonaktifkan URL secara otomatis.

**Dua kuota yang dipakai:**

| Kuota | Arti | Free (default) | Premium (default) |
|---|---|---|---|
| Active URLs | URL yang bisa redirect (`is_active = true` dan belum dihapus) | 20 | 50 |
| Total URLs | Semua URL tersimpan, termasuk nonaktif | 100 | 500 |

Angka total dapat diubah lewat konfigurasi plan.

**Aturan downgrade:**
1. Semua URL lama tetap redirect (grandfathered).
2. User tidak bisa membuat URL baru atau restore selama jumlah aktif melebihi kuota Free.
3. Tampilkan banner peringatan over-quota.
4. Grace period 30 hari.
5. Setelah grace period, user harus memilih URL yang tetap aktif; sisanya menjadi **nonaktif**, bukan dihapus.
6. Analytics semua URL tetap dapat dilihat, dibatasi oleh **retensi analytics per plan** (bukan berdasarkan umur URL).

**Catatan:** opsi “URL paling lama tidak bisa diedit/dilihat analytics” tidak dipakai. Jika perlu membatasi biaya analytics, gunakan batas retensi per plan.

---

## PD-04 — Limit edit 10x/bulan (P0-05)

**Keputusan:**
- Limit edit adalah **total per akun**, bukan per URL.
- Hanya **edit konten yang berhasil** yang dihitung.
- Timezone acuan default: **`Asia/Jakarta`**.
- Semua timestamp disimpan dalam **UTC**; batas bulan dihitung dalam timezone user/default.
- Nanti dapat ditambah `TimeZoneId` di profil user bila dibutuhkan.

**Yang dihitung:**
- Perubahan destination URL.
- Perubahan short code (jika di masa depan diizinkan lewat fitur alias).

**Yang tidak dihitung:**
- Edit yang gagal validasi.
- Restore.
- Menonaktifkan/mengaktifkan URL.
- Perubahan metadata non-konten.

**Implementasi:**
- Gunakan tabel counter generik `user_usage_counters(user_id, metric, period_start, value)` dengan row lock/increment dalam transaksi, sehingga dua request edit bersamaan tidak bisa lolos melewati limit. Untuk edit, metric = `url_edit`.
- `period_start` adalah awal periode (bulanan = tanggal 1) berdasarkan timezone acuan; metric lain (mis. create, api call) bisa ditambah tanpa migrasi skema.
- Pengecekan kuota dan edit dilakukan di service domain, bukan di endpoint.

---

## PD-05 — Aturan custom slug (P0-06)

**Keputusan:**

| Aturan | Nilai |
|---|---|
| Panjang | 4–32 karakter |
| Charset | `a-z`, `0-9`, `-` |
| Huruf besar | Dinormalisasi ke lowercase |
| Awal/akhir | Harus alfanumerik |
| Hyphen ganda | Tidak boleh (`--`) |
| Underscore, titik, spasi, emoji, Unicode | Tidak boleh |
| Uniqueness | Case-insensitive |
| Reserved words | Dilarang, disimpan di config |
| Profanity | Denylist sederhana + tombol/laporan abuse |

**Contoh valid:** `promo-2026`, `tron-ares`, `my-link`.  
**Contoh tidak valid:** `api` (reserved), `promo_2026` (underscore), `-promo` / `promo-` (awal/akhir), `promo--2026` (hyphen ganda), `abc` (terlalu pendek).

**Reserved words minimal (config):**
```text
api, auth, app, admin, dashboard, ads, assets, static,
health, alive, metrics, scalar, openapi, swagger,
login, logout, register, settings, profile, billing,
pricing, terms, privacy, about, contact, help, support,
status, docs, blog, favicon.ico, robots.txt, sitemap.xml,
.well-known, _
```

**Catatan:**
- Slug yang “mirip kode acak” (mis. 7 karakter alfanumerik) tetap diizinkan; tampilkan badge “Custom” di dashboard.
- Custom slug hanya untuk plan yang mengizinkannya (konfigurasi plan).
- Validasi reserved/profanity tidak di-hardcode di validator; ambil dari konfigurasi.

---

## PD-06 — Retensi & restore (P0-07)

**Keputusan:**
- Soft delete menandai `DeletedAt` pada `ShortUrl`, `ShortUrlChange`, dan `ShortUrlClick` (cascade soft delete).
- Global query filter menyembunyikan data yang sudah di-soft-delete.
- Restore hanya oleh owner.
- Restore mengembalikan short URL beserta changes dan clicks yang masih ada (clear `DeletedAt`).
- Restore harus invalidasi cache short code dan mengecek kuota aktif.
- Setelah **90 hari** sejak `deleted_at`, short URL dihapus permanen bersama seluruh changes dan clicks (cascade hard delete) dan cache dibersihkan.
- Job cleanup berjalan harian.

**Catatan:** jika retensi raw clicks lebih pendek dari 90 hari, clicks yang sudah terhapus tidak dapat ikut di-restore. Retensi analytics perlu diselaraskan atau didokumentasikan.

---

## PD-07 — Privasi analytics (P0-08)

**Keputusan:**
- IP **tidak disimpan mentah**.
- GeoIP lookup dilakukan **sebelum** IP di-hash.
- IP disimpan sebagai **HMAC-SHA256(IP, server_secret)**, dipotong 32 karakter hex.
- GeoIP disimpan sampai level kota: `country`, `city`, `latitude`, `longitude`.
- Koordinat dibulatkan ke 2 desimal (±1 km); tidak menyimpan alamat/street.

**Retensi default:**

| Data | Retensi |
|---|---|
| Raw clicks | 90 hari |
| Daily aggregates | 2 tahun |
| Monthly aggregates | permanent |
| IP hash | mengikuti raw clicks (90 hari) |

**Retensi per plan (configurable):**
- Free: 30 hari.
- Premium: 365 hari.

**Consent/cookie:**
- Cookie essential (auth, visitor ad frequency) tidak memerlukan banner consent, tetapi dijelaskan di privacy policy.
- Google Ads/personalization dan marketing cookie memerlukan consent (CMP) untuk EU/UK.
- Untuk Indonesia (UU PDP), minimal sediakan privacy policy dan mekanisme opt-out; transparansi penggunaan data.
- Cookie banner/CMP disiapkan sebelum Google Ads production, bukan sebelum MVP internal.

---

## PD-08 — Edit URL: short code immutable, destination editable (P0-03)

**Keputusan:**
- **Short code immutable** — tidak bisa diubah setelah dibuat.
- Yang bisa diedit oleh Premium: **destination URL**.
- Maksimal 10 edit per bulan per akun (lihat PD-04).
- Setiap perubahan destination dicatat di `ShortUrlChange` (`OriginalUrlBefore`, `OriginalUrlAfter`).
- `ShortUrlChange` tidak memiliki kolom short code before/after karena short code immutable.
- Link lama tidak pernah mati; analytics tetap menempel ke short URL yang sama.
- Free: tidak bisa edit.

**Fitur ganti slug di masa depan (belum sekarang):**
- Tambahkan tabel `ShortUrlAlias(OldCode, ShortUrlId, CreatedAt)`.
- Kode lama tetap redirect ke URL yang sama; kode baru menjadi kode utama.
- Keduanya di-cache; perubahan kode dihitung 1 edit.
- Tidak diimplementasikan pada fondasi saat ini.

---

## PD-09 — Fondasi fleksibel untuk scope Free/Premium (catatan, scope belum final)

> Scope Free/Premium masih dalam pertimbangan. Karena itu aturan plan tidak boleh di-hardcode di endpoint.

**Pendekatan:**
- Plan disimpan sebagai konfigurasi + policy.
- Gunakan `PlanType` (enum/string), bukan `bool IsPremium`, agar mudah menambah tier.
- Service yang disarankan:
  - `IPlanPolicy` → mengembalikan `PlanLimits` untuk user.
  - `IQuotaService` → cek kuota active/total.
  - `IEditLimitService` → cek dan increment edit bulanan.
  - `IRedirectPolicy` → menentukan status 301/302 dan apakah perlu iklan.
  - `IAdGate` → cek window visitor 15 menit; no-op untuk plan tanpa ads.
  - `IAnalyticsRetentionPolicy` → menentukan rentang data yang boleh dilihat.
- Endpoint memanggil policy/service, bukan menyimpan aturan plan sendiri.

**Contoh konfigurasi awal (angka dapat berubah):**
```json
"Plans": {
  "Free": {
    "MaxActiveUrls": 20,
    "MaxTotalUrls": 100,
    "CustomSlug": false,
    "AdsEnabled": true,
    "RedirectStatus": 302,
    "EditsPerMonth": 0,
    "AnalyticsRetentionDays": 30
  },
  "Premium": {
    "MaxActiveUrls": 50,
    "MaxTotalUrls": 500,
    "CustomSlug": true,
    "AdsEnabled": false,
    "RedirectStatus": 301,
    "EditsPerMonth": 10,
    "AnalyticsRetentionDays": 365
  }
}
```

**Contoh hasil keputusan redirect:**
```csharp
public record RedirectDecision(
    string DestinationUrl,
    int StatusCode,
    bool RequiresAd,
    int CacheMaxAgeSeconds);
```

Konfigurasi dapat dipindah ke tabel database nanti tanpa mengubah interface policy. Saat scope sudah final, cukup sesuaikan nilai config dan test per plan.

---

## PD-10 — Auth & session (P0-11)

**Keputusan:**
- **Access token**: JWT, berlaku **15 menit**.
- **Refresh token**: opaque random, berlaku **30 hari**, disimpan di DB hanya sebagai **hash**, **rotasi setiap refresh**.
- **Reuse detection**: refresh token yang sudah dicabut/dirotasi dipakai ulang → cabut **semua** refresh token user.
- **Cookie refresh**: `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/api/v1/auth`.
- **Logout**: mencabut refresh token aktif + menghapus cookie/client token.
- **Verifikasi email**: wajib sebelum login/akses endpoint terproteksi; token single-use berlaku **24 jam**; resend cooldown **60 detik**.
- **Reset password**: token single-use berlaku **1 jam**; response selalu `202` generik (tidak membocorkan email terdaftar); berhasil reset mencabut **semua** refresh token.
- **Ganti password**: mencabut semua refresh token user.
- **Password policy**: mengikuti konfigurasi ASP.NET Identity yang sudah ada (`IdentityConfig`).
- **Lockout**: 5 kali gagal login → lockout 15 menit; pesan error seragam.
- **Rate limit auth**: login/register/refresh/forgot-password/reset-password dibatasi per IP + email.
- **Google OAuth**: memakai **ID token flow** (Google Identity Services); auto-link ke akun existing berdasarkan **email Google yang verified**; user baru mendapat role `User` + plan `Free` dan email dianggap terverifikasi.
- **Link/unlink Google dari Settings**: **Deferred** (tidak masuk MVP).
- **Plan di token**: `plan` boleh ada di claim untuk UI, tetapi pengecekan kuota/policy membaca **DB/policy** sebagai sumber otoritatif agar perubahan plan langsung berlaku.
- **Penyimpanan plan**: `plan_type` adalah kolom domain di tabel `users` (Identity user table, lewat custom `User : IdentityUser<Guid>`), **bukan** role dan **bukan** claim. `user_claims` bukan sumber kebenaran plan.
- **Deferred**: 2FA, hapus akun mandiri, manajemen sesi/device.
- **Provider email**: abstraksi `IEmailSender`; provider konkret dipilih saat implementasi.

**Dampak:** `01-authentication.md` menjadi **Decided**; `Q-08` ditutup. Detail endpoint ada di `docs/api-contract.md` §2.1.

---

## Dampak ke Implementasi Berikutnya

- Perlu kolom/representasi **IP hash** (atau sesuaikan `ShortUrlClick` yang ada).
- Perlu tabel **`user_usage_counters`** untuk limit pemakaian per user (termasuk edit bulanan).
- Perlu konfigurasi **PlanLimits** dan service policy.
- Perlu middleware/helper untuk **Cache-Control** redirect.
- Perlu mekanisme **signed cookie + Redis** dan **bot/HEAD handling**.
- Perlu job harian **retensi 90 hari** dan **retensi raw clicks**.
- Perlu consent/CMP sebelum Google Ads production.

Keputusan 0.2 (kontrak API) tercatat di [`docs/api-contract.md`](./api-contract.md) dan 0.3 (ERD) di [`docs/domain-model.md`](./domain-model.md). Dokumen ADR terpisah tidak dibuat.
