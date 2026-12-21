# Feature Scope — URL Shortener

> Status: **Draft v1**
> Tanggal: 2026-12-21
> Sumber: [`../brainstorming.md`](../brainstorming.md), [`../decisions.md`](../decisions.md), [`../pre-development-plan.md`](../pre-development-plan.md)

Katalog cakupan fitur per **capability**. Dokumen ini menjawab *"fitur apa saja yang ada, sampai mana batasnya, untuk plan apa, dan statusnya apa"*.

---

## 1. Cara membaca dokumen ini

### Peran dokumen

| Pertanyaan | Dokumen |
|---|---|
| Kenapa memilih cara itu? | [`../decisions.md`](../decisions.md) → `PD-xx` |
| Fitur apa saja & batasnya di mana? | **dokumen ini** |
| Perilaku persis & kapan dianggap selesai? | `openspec/specs/<capability>/spec.md` |
| Apa yang dikerjakan di increment ini? | `openspec/changes/<change-id>/` |
| Tabel & kolom? | [`../domain-model.md`](../domain-model.md) (0.3) |
| Endpoint & error code? | [`../api-contract.md`](../api-contract.md) (0.2) |

Dokumen ini **tidak menyalin** isi keputusan. Ia hanya merujuk `→ PD-xx`, sehingga saat aturan berubah cukup ubah PD dan scope tidak basi.

### Konvensi ID

| Prefix | Arti | Contoh |
|---|---|---|
| `R-<CAP>-nn` | Requirement ringkas (belum scenario) | `R-URL-03` |
| `UC-<CAP>-nn` | Use case utama | `UC-URL-02` |
| `PD-xx` | Keputusan produk di `decisions.md` | `PD-05` |

ID requirement bersifat stabil. Jika requirement dihapus, jangan pakai ulang nomornya.

> Bagian **Requirements** di seluruh file capability ditulis dalam bahasa Inggris agar kalimat requirement lebih natural dan presisi. Bagian lain tetap Bahasa Indonesia.

### Arti status

| Status | Arti |
|---|---|
| **Decided** | Aturan sudah diputuskan di `decisions.md` |
| **Draft** | Arah sudah ada, detail belum diputuskan |
| **Deferred** | Disepakati ditunda, bukan dibuang |
| **Out-of-MVP** | Tidak dikerjakan pada MVP |

### Arti kolom plan

`✓` tersedia · `✗` tidak tersedia · `TBD` belum diputuskan (jangan dianggap `✗`) · `—` tidak relevan

> Scope Free/Premium **belum final**. Nilai `TBD` sengaja dipakai agar fondasi tidak mengunci keputusan yang belum diambil. Angka pada matriks adalah default yang bisa diubah lewat konfigurasi (`PD-09`).

---

## 2. Ringkasan capability

| ID | Capability | Actor utama | Status | File |
|---|---|---|---|---|
| `authentication` | Daftar, login, token, verifikasi email, reset password, Google OAuth | visitor, user | Decided | [`01-authentication.md`](./01-authentication.md) |
| `plans-entitlements` | Plan, limit, kuota, policy | user | Decided | [`02-plans-entitlements.md`](./02-plans-entitlements.md) |
| `url-management` | Buat, lihat, ubah, nonaktifkan, hapus, pulihkan short URL | user | Decided | [`03-url-management.md`](./03-url-management.md) |
| `redirect-delivery` | Resolusi short code → redirect publik | public visitor | Decided | [`04-redirect-delivery.md`](./04-redirect-delivery.md) |
| `ads-interstitial` | Halaman iklan + window bebas iklan | public visitor | Decided | [`05-ads-interstitial.md`](./05-ads-interstitial.md) |
| `analytics` | Pencatatan klik, agregasi, pembacaan statistik | user | Decided | [`06-analytics.md`](./06-analytics.md) |
| `dashboard-ui` | Shell dashboard, navigasi, state, tema | user | Draft | [`07-dashboard-ui.md`](./07-dashboard-ui.md) |
| `settings-profile` | Profil, password, preferensi, info plan | user | Draft | [`08-settings-profile.md`](./08-settings-profile.md) |
| `admin-abuse` | Laporan, blokir, takedown | admin | Deferred | [`09-admin-abuse.md`](./09-admin-abuse.md) |

> **Penomoran file:** `00-` … `09-` hanya urutan baca (fondasi → domain → UI → ditunda), **bukan** urutan pengerjaan atau prioritas. Urutan implementasi tetap mengikuti `../pre-development-plan.md`. Nama capability di OpenSpec tidak memakai nomor (`openspec/specs/<capability>/spec.md`).

### Batas antar capability

- **Capability ≠ halaman UI.** `DashboardPage` bukan capability; `dashboard-ui` adalah shell dan pola UI. Isi halaman tetap milik capability domainnya (`analytics`, `url-management`).
- **`plans-entitlements` tidak memiliki endpoint sendiri.** Ia dipanggil capability lain lewat policy (`PD-09`).
- **`redirect-delivery` tidak menampilkan UI.** Ia mengembalikan keputusan redirect; `ads-interstitial` yang menangani halaman iklan.
- **`analytics` mencatat klik; `redirect-delivery` yang memicu pencatatan.** Pencatatan tidak boleh memblokir redirect.

---

## 3. Peta ke OpenSpec

```text
docs/feature-scope/<nn>-<capability>.md   →  openspec/specs/<capability>/spec.md
        (cakupan & batas)                    (requirement + scenario)
                    ↓
        openspec/changes/<change-id>/    (satu increment, bisa di-archive)
```

| Capability | Spec OpenSpec | Change pertama yang disarankan |
|---|---|---|
| `authentication` | `openspec/specs/authentication/spec.md` | `harden-auth` |
| `plans-entitlements` | `openspec/specs/plans-entitlements/spec.md` | `add-plan-policy` |
| `url-management` | `openspec/specs/url-management/spec.md` | `add-url-lifecycle` |
| `redirect-delivery` | `openspec/specs/redirect-delivery/spec.md` | `add-plan-aware-redirect` |
| `ads-interstitial` | `openspec/specs/ads-interstitial/spec.md` | `add-free-ads-window` |
| `analytics` | `openspec/specs/analytics/spec.md` | `add-click-analytics` |
| `dashboard-ui` | `openspec/specs/dashboard-ui/spec.md` | `add-url-dashboard` |
| `settings-profile` | `openspec/specs/settings-profile/spec.md` | `add-settings-page` |
| `admin-abuse` | — (belum) | — |

Urutan pengerjaan mengikuti `../pre-development-plan.md`, bukan urutan tabel ini.

---

## 4. Cross-cutting requirements

Berlaku untuk semua capability; tidak punya file sendiri.

| ID | Requirement |
|---|---|
| `XC-01` | Semua timestamp disimpan **UTC**; tampilan mengikuti timezone user/default `Asia/Jakarta` (`PD-04`). |
| `XC-02` | API versioning via URL segment `/api/v{version}`; perubahan breaking wajib versi baru. |
| `XC-03` | Endpoint terproteksi mengembalikan `401` tanpa JWT valid, `403` untuk resource milik user lain. |
| `XC-04` | Resource milik user lain diperlakukan sebagai **tidak ditemukan** (`404`), bukan `403`, untuk mencegah enumerasi. |
| `XC-05` | Rate limiting pada endpoint publik (login, register, shorten, redirect). |
| `XC-06` | Validasi URL hanya `http`/`https`; tolak skema lain, IP privat, dan URL loopback. |
| `XC-07` | Data pribadi mengikuti `PD-07`: IP di-HMAC, GeoIP level kota, retensi berjenjang. |
| `XC-08` | Observability memakai OpenTelemetry (aksi user, exception, latency). |
| `XC-09` | Semua respons error memakai ProblemDetails RFC 9457 konsisten (`type`, `title`, `status`, `detail`, `code`, `errors`) — didefinisikan di [`../api-contract.md`](../api-contract.md). |
| `XC-10` | UI wajib punya state `loading`, `empty`, dan `error`; tidak boleh menampilkan data palsu saat gagal. |

---

## 5. Ditunda & di luar MVP

| Fitur | Status | Catatan |
|---|---|---|
| Ganti short code setelah dibuat | Deferred | Butuh `ShortUrlAlias` (`PD-08`) |
| Billing / payment gateway / invoice | Out-of-MVP | Plan diubah manual dulu |
| Bulk import CSV | Deferred | — |
| Custom domain per user | Deferred | — |
| QR code | Deferred | Bisa ditambah tanpa ubah model |
| Export CSV analytics | Deferred | — |
| API key untuk integrasi | Deferred | — |
| 2FA | Deferred | — |
| Admin panel penuh | Deferred | `09-admin-abuse.md` |
| Realtime dashboard (SignalR) | Out-of-MVP | Ditolak; pakai polling |
| Tema `system` (3-state) | Out-of-MVP | Ditolak; hanya light/dark |

---

## 6. Pertanyaan terbuka

| # | Pertanyaan | Mengunci |
|---|---|---|
| Q-01 | Scope final Free vs Premium (fitur mana yang berbayar) | Semua matriks plan |
| Q-02 | Angka kuota & retensi final per plan | `PD-09` config |
| Q-03 | Apakah Free boleh menghapus URL permanen sebelum 90 hari | `url-management` |
| Q-04 | Apakah visitor boleh menutup halaman iklan tanpa klik | `ads-interstitial` |
| Q-05 | Sumber iklan (Google Ads vs house ads) & kebijakan consent | `ads-interstitial` |
| Q-06 | Apakah analytics Free dibatasi jumlah URL, bukan hanya retensi | `analytics` |
| Q-07 | Perlu admin role sejak MVP atau cukup manual di DB | `admin-abuse` |

> `Q-08` (token lifetime, rotasi refresh, provider email) sudah ditutup oleh `PD-10`.

Jawaban atas pertanyaan ini dicatat sebagai `PD-xx` baru di `../decisions.md`, lalu matriks di dokumen ini diperbarui.
