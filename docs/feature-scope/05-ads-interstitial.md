# Capability: `ads-interstitial`

> Status: **Decided** (`PD-01`, `PD-07`)
> Actor: public visitor
> Spec OpenSpec: `openspec/specs/ads-interstitial/spec.md`

## Tujuan

Menampilkan halaman iklan pada kunjungan pertama link Free, lalu membebaskan iklan selama window tertentu untuk kunjungan berikutnya.

## In scope

- Halaman iklan (Vue) dengan tombol lanjut.
- Identitas visitor: signed cookie `visitor_id`.
- Window bebas iklan **fixed 15 menit** per `(visitor, shortUrl)` di Redis.
- Fallback hash `IP + User-Agent + shortUrl` bila cookie tidak tersedia.
- Pengecualian `HEAD` dan bot/crawler.
- Kebijakan consent/CMP untuk iklan personalisasi.
- Konfigurasi slot iklan.

## Out of scope

- Penjualan/mediasi iklan sendiri → **Out-of-MVP** (pakai jaringan iklan).
- Iklan di dalam dashboard → **Deferred**.
- A/B testing kreatif iklan → **Deferred**.
- Personalisasi berbasis profil user → **Deferred** (butuh consent).
- Iklan untuk plan berbayar → **tidak ada**.

## Requirements

| ID | Requirement |
|---|---|
| `R-ADS-01` | A Free link SHALL show the ad page on the first visit within the window. |
| `R-ADS-02` | The system SHALL use a signed `visitor_id` cookie (`HttpOnly`, `Secure`, `SameSite=Lax`). |
| `R-ADS-03` | The window SHALL be fixed at 15 minutes per `(visitor, shortUrl)`; repeat clicks SHALL NOT extend it. |
| `R-ADS-04` | Visits within the window SHALL redirect directly without ads. |
| `R-ADS-05` | When the cookie is unavailable, the system SHALL fall back to a hash of `IP + UA + shortUrl`. |
| `R-ADS-06` | When the fallback also fails, the system SHALL show the ad page (fail-safe). |
| `R-ADS-07` | `HEAD` requests and bots/crawlers SHALL never see the ad page. |
| `R-ADS-08` | The ad page SHALL provide a continue button; visitors SHALL NOT be forced to wait 15 minutes. |
| `R-ADS-09` | Plans without ads SHALL never trigger the ad page (`IAdGate` no-op). |
| `R-ADS-10` | The ad cookie SHALL be explained in the privacy policy; personalized ads require consent. |
| `R-ADS-11` | `/ads/*` SHALL be disallowed in `robots.txt`. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-ADS-01` | Kunjungan pertama → halaman iklan → lanjut ke tujuan | Free |
| `UC-ADS-02` | Kunjungan kedua dalam 15 menit → langsung redirect | Free |
| `UC-ADS-03` | Kunjungan setelah 15 menit → iklan lagi | Free |
| `UC-ADS-04` | Private mode / cookie diblokir → fallback hash | Free |
| `UC-ADS-05` | Bot membuka link → tanpa iklan | Free |

## Matriks plan

| Perilaku | Free | Premium | Catatan |
|---|---|---|---|
| Halaman iklan | ✓ | ✗ | |
| Window bebas iklan | 15 menit | tidak berlaku | |
| Cookie `visitor_id` | ✓ | opsional | tetap berguna untuk frekuensi |
| Consent/CMP | TBD | TBD | wajib sebelum iklan personalisasi |

## Dependensi & data

- Redis key: `ads:{shortUrlId}:{visitorId}`, TTL 15 menit.
- Capability: `redirect-delivery` (titik masuk), `plans-entitlements` (`IAdGate`), `analytics` (klik tetap dicatat saat redirect final).
- Frontend: `pages/public/RedirectAdPage.vue`.
- Data pribadi mengikuti `PD-07`.

## Acceptance criteria

- Tiga kunjungan berurutan: iklan → langsung → langsung (masih dalam 15 menit).
- Kunjungan ke-4 setelah window habis: iklan muncul lagi dan window baru dimulai.
- Window per link, bukan global: membuka link Free lain tetap memunculkan iklan.
- Menghapus cookie tidak menyebabkan error; fallback berjalan.
- Bot dan `HEAD` tidak menghasilkan tampilan iklan.

## Status & catatan

- Belum ada implementasi apa pun di repo.
- Belum diputuskan: apakah visitor boleh menutup halaman tanpa lanjut (Q-04), dan sumber iklan (Q-05).
