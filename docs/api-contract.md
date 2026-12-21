# API Contract — v1 (Draft)

> Status: **Draft v1**
> Tanggal: 2026-12-21
> Basis: [`decisions.md`](./decisions.md) (`PD-01`…`PD-09`), [`feature-scope/00-README.md`](./feature-scope/00-README.md)
> Sifat: kontrak awal; fitur masih bisa berubah sebelum implementasi fitur. Perubahan breaking wajib lewat versi baru (`XC-02`).

---

## 1. Konvensi umum

| Aspek | Konvensi |
|---|---|
| Base URL API | `/api/v1` |
| Format | JSON `application/json`; error `application/problem+json` |
| Nama field JSON | `camelCase` |
| Resource | plural, `kebab-case` → `short-urls` |
| Timestamp | ISO 8601 UTC, contoh `2026-12-21T08:00:00Z` |
| ID resource | `Guid` string (kecuali ID internal click yang tidak diekspos) |
| Auth | `Authorization: Bearer <accessToken>` |
| Refresh token | cookie `refresh_token` (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/api/v1/auth`) |
| Timezone tampilan | default `Asia/Jakarta`; perhitungan limit mengikuti timezone user (`PD-04`) |

### Auth & role

- **Role**: `User`, `Admin`. Semua pendaftar mendapat role `User`.
- **Plan**: `Free`, `Premium`. Semua pendaftar mendapat plan `Free`; Premium adalah perubahan plan, bukan role. Plan disimpan sebagai kolom `plan_type` di tabel `users` (Identity user table), bukan role/claim.
- **Owner**: bukan role. Owner adalah user yang memiliki resource (`ShortUrl.UserId`). Setiap query resource wajib memfilter `UserId` milik pemanggil; resource milik orang lain diperlakukan `404` (`XC-04`).
- `Admin` tidak otomatis menjadi owner URL milik user lain.

---

## 2. Endpoint

### 2.1 Auth

| Method | Path | Auth | Request | Response sukses | Error utama |
|---|---|---|---|---|---|
| POST | `/api/v1/auth/register` | Publik | `{ email, password, displayName? }` | `201` `{ id, email, requiresEmailConfirmation: true }` | `400 validation_failed`, `409 email_already_registered`, `429` |
| POST | `/api/v1/auth/login` | Publik | `{ email, password }` | `200` `{ accessToken, expiresIn, tokenType: "Bearer", user }` + set cookie refresh | `401 invalid_credentials`, `403 email_not_confirmed`, `429` |
| POST | `/api/v1/auth/refresh` | Cookie refresh | — | `200` `{ accessToken, expiresIn }` + rotasi cookie | `401 invalid_refresh_token` |
| POST | `/api/v1/auth/logout` | Bearer atau cookie refresh | — | `204` | `401` |
| GET | `/api/v1/auth/me` | Bearer | — | `200` `{ id, email, displayName, role, plan, timeZoneId, createdAt }` | `401` |
| POST | `/api/v1/auth/confirm-email` | Publik | `{ token }` | `204` | `400 invalid_token`, `400 expired_token` |
| POST | `/api/v1/auth/resend-confirmation` | Publik | `{ email }` | `202` (generik) | `429` |
| POST | `/api/v1/auth/forgot-password` | Publik | `{ email }` | `202` (generik, tidak membocorkan email terdaftar) | `429` |
| POST | `/api/v1/auth/reset-password` | Publik | `{ token, newPassword }` | `204` | `400 invalid_token`, `400 expired_token`, `400 validation_failed` |
| POST | `/api/v1/auth/google` | Publik | `{ idToken }` (Google Identity Services) | `200` sama seperti login + set cookie refresh | `401 invalid_google_token`, `403` |

Catatan:

- Register tidak langsung mengeluarkan token; user harus verifikasi email (`R-AUTH-12`).
- Refresh token berputar setiap dipakai; reuse token lama mencabut semua sesi user (`R-AUTH-11`).
- Reset password berhasil mencabut semua refresh token user (`R-AUTH-14`).
- Logout mencabut refresh token aktif di server dan menghapus cookie/client token.
- Token email: konfirmasi berlaku 24 jam, reset password 1 jam; keduanya single-use (`PD-10`).
- Link di email mengarah ke halaman frontend, lalu frontend memanggil endpoint POST di atas dengan token.

### 2.2 Short URLs

| Method | Path | Auth | Request / query | Response sukses | Error utama |
|---|---|---|---|---|---|
| POST | `/api/v1/short-urls` | Bearer | `{ originalUrl, customSlug? }` + opsional `Idempotency-Key` | `201` resource + `Location` | `400 validation_failed`, `403 plan_feature_not_allowed`, `409 short_code_taken`, `409 quota_exceeded`, `409 idempotency_key_conflict` |
| GET | `/api/v1/short-urls` | Bearer | `?page&pageSize&status&search&sort` | `200` envelope pagination | `400 validation_failed` |
| GET | `/api/v1/short-urls/{id}` | Bearer (owner) | — | `200` resource | `404` |
| PATCH | `/api/v1/short-urls/{id}` | Bearer (owner, Premium) | `{ originalUrl }` | `200` resource | `403 plan_feature_not_allowed`, `404`, `409 edit_limit_exceeded`, `400 validation_failed` |
| DELETE | `/api/v1/short-urls/{id}` | Bearer (owner) | — | `204` (soft delete) | `404` |
| POST | `/api/v1/short-urls/{id}/restore` | Bearer (owner) | — | `200` resource | `404`, `409 quota_exceeded` |
| POST | `/api/v1/short-urls/{id}/activate` | Bearer (owner) | — | `200` resource | `404`, `409 quota_exceeded` |
| POST | `/api/v1/short-urls/{id}/deactivate` | Bearer (owner) | — | `200` resource | `404` |
| GET | `/api/v1/short-urls/{id}/changes` | Bearer (owner) | `?page&pageSize` | `200` envelope pagination | `404` |

#### Resource shape

```json
{
  "id": "0f6e7d0c-6a7b-4c4d-9f6e-0c1a2b3c4d5e",
  "shortCode": "promo-2026",
  "shortUrl": "https://tron.net/promo-2026",
  "originalUrl": "https://example.com/promo",
  "isActive": true,
  "createdAt": "2026-12-21T08:00:00Z",
  "updatedAt": "2026-12-21T08:00:00Z",
  "deletedAt": null
}
```

#### Query list

- `page` default `1`; `pageSize` default `20`, maksimal `100`.
- `status`: `active` | `inactive` | `deleted`. `deleted` dipakai untuk melihat URL yang bisa di-restore.
- `search`: cocok ke `shortCode` dan `originalUrl`.
- `sort`: whitelist `createdAt`, `updatedAt`, `shortCode`; prefix `-` untuk descending, contoh `sort=-createdAt`.
- List hanya mengembalikan URL milik user login.

#### Changes shape

```json
{
  "id": "…",
  "originalUrlBefore": "https://example.com/old",
  "originalUrlAfter": "https://example.com/new",
  "createdAt": "2026-12-21T09:00:00Z"
}
```

- `shortCodeBefore`/`shortCodeAfter` tidak dipakai pada MVP karena short code immutable (`PD-08`).
- Edit yang gagal validasi atau ditolak limit tidak dicatat dan tidak dihitung (`PD-04`).

#### Idempotency create

- Header opsional (disarankan dari UI): `Idempotency-Key: <uuid>`.
- Disimpan per user; TTL 24 jam.
- Key sama + body sama → response yang sama, tidak membuat URL baru.
- Key sama + body berbeda → `409 idempotency_key_conflict`.

### 2.3 Analytics

Semua endpoint analytics wajib login, hanya menghitung URL milik user, dan dibatasi retensi plan (`PD-07`).

Endpoint dipisah berdasarkan **bentuk query/response** (`summary`, `timeseries`, `breakdown`, `heatmap`), bukan dipisah per URL. Semua endpoint menerima filter opsional `urlId`, sehingga analytics satu short URL memakai endpoint yang sama dengan menambahkan `?urlId={id}`; tanpa `urlId` hasilnya agregat seluruh URL milik user.

| Method | Path | Query | Response |
|---|---|---|---|
| GET | `/api/v1/analytics/summary` | `from?`, `to?`, `urlId?` | `200` `{ totalClicks, topUrls, effectiveFrom, effectiveTo, retentionDays }` |
| GET | `/api/v1/analytics/timeseries` | `from?`, `to?`, `urlId?`, `granularity=day\|week\|month` | `200` `{ granularity, points: [{ bucketStart, clicks }] }` |
| GET | `/api/v1/analytics/breakdown` | `from?`, `to?`, `urlId?`, `dimension=country\|device\|referrer` | `200` `{ dimension, items: [{ key, label, clicks }] }` |
| GET | `/api/v1/analytics/heatmap` | `from?`, `to?`, `urlId?` | `200` `{ points: [{ country, city, latitude, longitude, clicks }] }` |

Aturan:

- `from` inclusive, `to` exclusive; jika kosong memakai default rentang yang diizinkan plan.
- Rentang di luar retensi plan dipotong ke batas retensi; response mengembalikan `effectiveFrom`/`effectiveTo`.
- `urlId` wajib milik user; URL milik orang lain → `404`.
- Angka Premium bersifat approximate karena `301` + cache browser (`PD-02`).
- Koordinat heatmap sudah dibulatkan 2 desimal (`PD-07`).

### 2.4 Settings & profile

| Method | Path | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/v1/me/profile` | Bearer | — | `200` profil (boleh sama dengan `/auth/me`) |
| PATCH | `/api/v1/me/profile` | Bearer | `{ displayName?, timeZoneId? }` | `200` profil |
| POST | `/api/v1/me/change-password` | Bearer | `{ currentPassword, newPassword }` | `204` |
| GET | `/api/v1/me/usage` | Bearer | — | `200` `{ plan, limits, usage: { activeUrls, totalUrls, editsThisMonth, period } }` |
| GET | `/api/v1/me/preferences` | Bearer | — | `200` `{ theme, timeZoneId }` |
| PATCH | `/api/v1/me/preferences` | Bearer | `{ theme?, timeZoneId? }` | `200` preferensi |

Catatan: perilaku pencabutan token saat ganti password masih terbuka (`08-settings-profile.md`); default rekomendasi: cabut refresh token lain setelah password berhasil diubah.

### 2.5 Public redirect & iklan

| Method | Path | Auth | Fungsi |
|---|---|---|---|
| GET/HEAD | `/{shortCode}` | Publik | Resolve short code → redirect sesuai plan/status |
| GET | `/ads/{shortCode}` | Publik | Halaman iklan interstitial (HTML/SPA route, bukan JSON API) |

Alur iklan Free:

```text
GET /{shortCode}
  → bot/HEAD/nonaktif/deleted: sesuai matriks redirect
  → iklan belum perlu (window aktif): 302 ke destination, catat klik
  → iklan perlu: 302 ke /ads/{shortCode}

GET /ads/{shortCode}
  → tampilkan halaman iklan + set Redis window 15 menit
  → tombol "Lanjut" mengarah ke GET /{shortCode}

GET /{shortCode} (setelah lanjut)
  → window aktif → 302 ke destination + catat klik
```

Alasan tombol lanjut kembali ke `/{shortCode}`, bukan langsung ke destination:

- Resolusi tujuan tetap satu pintu di server (`redirect-delivery`).
- Klik tercatat saat benar-benar terjadi redirect final.
- Jika destination diedit/dinonaktifkan/dihapus saat halaman iklan terbuka, keputusan redirect tetap memakai data terbaru.
- Destination tidak perlu diekspos di halaman iklan dan tidak bisa di-bypass dari client.
- Extra hop hanya redirect server-side, bukan halaman tambahan.

#### Matriks redirect

| Kondisi | Status | Header | Iklan | Catat klik |
|---|---|---|---|---|
| Ditemukan, Premium | `301` | `Location`, `Cache-Control: public, max-age=300, must-revalidate` | Tidak | Ya (approximate) |
| Ditemukan, Free, window aktif | `302` | `Location`, `Cache-Control: no-store` | Tidak | Ya |
| Ditemukan, Free, perlu iklan | `302` | `Location: /ads/{shortCode}`, `Cache-Control: no-store` | Ya | Belum (dicatat saat redirect final) |
| Bot/crawler | `302` | `Location`, `Cache-Control: no-store` | Tidak | Tidak |
| `HEAD` | sama seperti GET | Header redirect tanpa body | Tidak | Tidak |
| Short code tidak ada/format invalid | `404` | `Cache-Control: no-store` | Tidak | Tidak |
| Nonaktif (`is_active=false`) | `410` | `Cache-Control: no-store` | Tidak | Tidak |
| Soft-deleted (≤ 90 hari) | `410` | `Cache-Control: no-store` | Tidak | Tidak |
| Diblokir admin (nanti) | `410` | `Cache-Control: no-store` | Tidak | Tidak |
| Expired (`expires_at`, ditunda) | `410` | kode `link_expired` | Tidak | Tidak |
| Hard-deleted (> 90 hari) | `404` | `Cache-Control: no-store` | Tidak | Tidak |

Catatan:

- Respons publik berupa halaman HTML sederhana untuk browser; JSON ProblemDetails bila `Accept: application/json`.
- Jangan membocorkan pemilik, plan, atau alasan internal di response publik.
- Setelah edit destination Premium, boleh sementara kirim `302 + no-store` sebelum kembali ke `301` (`PD-02`).

---

## 3. Format error (ProblemDetails)

Mengikuti RFC 9457 (`application/problem+json`):

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Active URL quota exceeded for your plan.",
  "instance": "/api/v1/short-urls",
  "code": "quota_exceeded",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
  "errors": {
    "originalUrl": ["URL must use http or https."]
  }
}
```

Aturan:

- `type` default **`about:blank`** sesuai RFC 9457; identitas error mesin memakai field `code` yang stabil.
- Jika nanti ada halaman dokumentasi error per kode, `type` boleh diisi URI dokumentasi resmi (bukan wajib).
- `title` ringkas; `detail` penjelasan untuk developer/user; `code` snake_case stabil; `errors` hanya untuk validasi field.
- `traceId` untuk korelasi log/trace; jangan pernah menyertakan stack trace di production.
- Jangan mengubah `code` yang sudah dipakai; tambahkan kode baru bila perlu.

### Daftar kode error awal

| `code` | Status | Arti |
|---|---|---|
| `validation_failed` | 400 | Request tidak valid; detail per field di `errors` |
| `unauthorized` | 401 | Token tidak ada/invalid/kedaluwarsa |
| `invalid_credentials` | 401 | Email/password salah |
| `invalid_refresh_token` | 401 | Refresh token invalid/dicabut/dipakai ulang |
| `invalid_google_token` | 401 | ID token Google tidak valid |
| `forbidden` | 403 | Role/plan tidak mengizinkan |
| `email_not_confirmed` | 403 | Akun belum verifikasi email |
| `plan_feature_not_allowed` | 403 | Fitur tidak tersedia untuk plan user |
| `not_found` | 404 | Resource tidak ada atau bukan milik user |
| `email_already_registered` | 409 | Email sudah terdaftar |
| `short_code_taken` | 409 | Short code/custom slug sudah dipakai |
| `quota_exceeded` | 409 | Kuota aktif/total penuh |
| `edit_limit_exceeded` | 409 | Limit edit bulanan habis |
| `idempotency_key_conflict` | 409 | Key sama, body berbeda |
| `rate_limit_exceeded` | 429 | Terlalu banyak request; ada `Retry-After` |
| `internal_error` | 500 | Kesalahan server; tanpa detail internal |

---

## 4. Pagination, sorting, filter

Response list:

```json
{
  "items": [],
  "page": 1,
  "pageSize": 20,
  "totalItems": 0,
  "totalPages": 0
}
```

- `page` ≥ 1, `pageSize` 1–100.
- Sorting dan filter hanya menerima field yang di-whitelist; parameter tidak dikenal → `400 validation_failed`.
- Endpoint analytics tidak memakai envelope pagination; memakai `from`/`to`/`urlId`/`granularity`/`dimension`.

---

## 5. Rate limiting

- Endpoint publik/auth (login, register, refresh, forgot-password, redirect, create URL) dibatasi rate limit.
- Response `429` memakai ProblemDetails dengan `code: rate_limit_exceeded` + header `Retry-After`.

---

## 6. Observability target

OpenTelemetry (trace, metric, structured log); dev melihat di Aspire dashboard, production lewat OTLP collector.

### Span/event domain

| Area | Span/event | Attribute aman |
|---|---|---|
| Auth | `auth.register`, `auth.login`, `auth.refresh`, `auth.logout`, `auth.confirm_email`, `auth.password_reset`, `auth.google` | `user.id`, `result`, `error.code` |
| Short URL | `short_url.create`, `short_url.update`, `short_url.activate`, `short_url.deactivate`, `short_url.soft_delete`, `short_url.restore` | `user.id`, `short_url.id`, `plan`, `result` |
| Redirect | `redirect.resolve` | `short_url.id`, `plan`, `cache.hit`, `requires_ad`, `is_bot`, `http.response.status_code` |
| Iklan | `ads.gate.check`, `ads.page.view` | `short_url.id`, `window.hit`, `visitor.source` (cookie/fallback) |
| Analytics | `analytics.record_click` (async), `analytics.query` | `short_url.id`, `dimension`, `range.days`, `cache.hit` |
| Job | `job.soft_delete_cleanup`, `job.raw_click_cleanup`, `job.aggregate_daily`, `job.aggregate_monthly` | `rows.affected`, `duration` |
| External | `email.send`, `geoip.lookup`, `google.token.verify` | `provider`, `result` |

### Metrics

- `redirect_duration_ms`, `redirect_cache_hit_ratio`
- `redirects_total{plan,status_code,requires_ad}`
- `ad_page_views_total`
- `click_queue_lag`, `click_queue_dropped_total`
- `analytics_query_duration_ms`
- `auth_failures_total{reason}`
- `job_duration_ms`, `job_rows_deleted_total`

### Aturan PII

Tidak boleh masuk span/log:

- IP mentah, email, password, token, cookie, header `Authorization`
- User-Agent mentah
- Destination URL lengkap beserta query string
- Koordinat presisi/alamat

Aman dipakai: `user.id` (Guid), `short_url.id`, `plan`, `error.code`, `cache.hit`, `status_code`.

- Structured log wajib membawa `traceId`/`spanId`.
- Sampling production: 10–20% untuk trace sukses, 100% untuk error.
- Health check tidak ditrace agar dashboard tidak penuh.

---

## 7. Yang belum final (sengaja draft)

- Provider email konkret dipilih saat implementasi (abstraksi `IEmailSender`; domain sudah final di `PD-10`).
- Sumber iklan & consent/CMP (`Q-05`).
- Admin/abuse endpoints (`09-admin-abuse.md`, Deferred).
- Detail bentuk response analytics (`summary`, `topUrls`) bisa disesuaikan saat implementasi UI.
