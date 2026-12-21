# Capability: `redirect-delivery`

> Status: **Decided** (`PD-01`, `PD-02`, `PD-03`)
> Actor: public visitor (tanpa login)
> Spec OpenSpec: `openspec/specs/redirect-delivery/spec.md`

## Tujuan

Menyelesaikan short code menjadi keputusan redirect yang benar sesuai plan pemilik link, tanpa mengorbankan kecepatan.

## In scope

- Resolusi `/{shortCode}` → destination URL.
- Lookup cache lebih dulu, fallback database.
- Status redirect per plan: `302` (Free), `301` + `Cache-Control` (Premium).
- Penanganan URL tidak ada, nonaktif, atau terhapus.
- Penanganan `HEAD`, bot/crawler, dan request tanpa User-Agent wajar.
- Pemicu pencatatan klik ke capability `analytics`.
- Invalidasi cache saat URL berubah.

## Out of scope

- Menampilkan halaman iklan → milik `ads-interstitial`.
- Redirect berbasis aturan geo/device (A/B, geo-targeting) → **Deferred**.
- Password-protected link → **Deferred**.
- Link kedaluwarsa otomatis (`expires_at`) → **Deferred**.
- Custom domain → **Deferred**.

## Requirements

| ID | Requirement |
|---|---|
| `R-RED-01` | The system SHALL resolve a case-insensitive short code to exactly one URL. |
| `R-RED-02` | The system SHALL check the cache before the database. |
| `R-RED-03` | URLs with `is_active = false` or a filled `deleted_at` SHALL NOT redirect. |
| `R-RED-04` | An unknown short code SHALL return `404`. |
| `R-RED-05` | An inactive or deleted URL SHALL return `410` if the short code previously existed. |
| `R-RED-06` | Plans without ads SHALL redirect with `301` and `Cache-Control: public, max-age=300, must-revalidate` (`PD-02`). |
| `R-RED-07` | Plans with ads SHALL redirect with `302` and no long-lived cache (`PD-02`). |
| `R-RED-08` | `HEAD` requests SHALL return redirect headers without ads and without click recording (`PD-01`). |
| `R-RED-09` | Bots/crawlers SHALL be redirected directly without ads and without click recording (`PD-01`). |
| `R-RED-10` | Click recording SHALL NOT block or fail the redirect. |
| `R-RED-11` | Edits, deactivation, deletion, and restore SHALL invalidate the cached short code. |
| `R-RED-12` | The redirect response SHALL NOT leak link owner data. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-RED-01` | Visitor membuka link Free (dengan iklan) | Free |
| `UC-RED-02` | Visitor membuka link Premium (langsung) | Premium |
| `UC-RED-03` | Bot membuka link | semua |
| `UC-RED-04` | Link nonaktif atau terhapus dibuka | semua |
| `UC-RED-05` | Destination baru diedit, cache harus segar | Premium |

## Matriks plan

| Perilaku | Free | Premium | Catatan |
|---|---|---|---|
| Status redirect | `302` | `301` | `PD-02` |
| `Cache-Control` | `no-store` | `public, max-age=300, must-revalidate` | |
| Halaman iklan | ✓ | ✗ | `PD-01` |
| Pencatatan klik | ✓ (akurat) | ✓ (approximate) | cache browser |
| Cache Redis | ✓ | ✓ | |

## Dependensi & data

- Tabel: `short_urls` (read).
- Capability: `plans-entitlements` (status & iklan), `ads-interstitial` (gate iklan), `analytics` (pencatatan klik).
- Cache: Redis/HybridCache, key per short code.

## Acceptance criteria

- Redirect bekerja tanpa query DB saat cache hit.
- `301` tidak dikirim untuk link yang menampilkan iklan.
- Bot dan `HEAD` tidak menambah data klik.
- Setelah edit destination, request berikutnya memakai URL baru (maksimal setelah invalidasi cache).
- Latensi redirect (cache hit) tetap dalam target `XC-08`.

## Status & catatan

- Endpoint `GET /{shortCode}` sudah ada, masih `302` untuk semua dan belum sadar plan.
- Konsekuensi `301` (analytics undercount) sudah diterima di `PD-02` dan tidak perlu diperdebatkan lagi.
