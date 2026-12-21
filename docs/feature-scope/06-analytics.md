# Capability: `analytics`

> Status: **Decided** (`PD-07`, `PD-02`)
> Actor: user (pemilik URL), public visitor (sumber data)
> Spec OpenSpec: `openspec/specs/analytics/spec.md`

## Tujuan

Mencatat klik pada short URL dan menyajikan statistik yang berguna tanpa menyimpan data pribadi berlebihan.

## In scope

- Pencatatan klik: waktu, IP hash, User-Agent, referrer, GeoIP level kota.
- Agregasi harian & bulanan.
- Ringkasan dashboard: total klik, tren waktu, top URL, referrer, device, negara/kota.
- Filter rentang waktu (`?since=`, `?until=`) dan per URL.
- Retensi berjenjang sesuai plan.
- Polling dari frontend (tanpa realtime).

## Out of scope

- Realtime push (SignalR/WebSocket) → **Out-of-MVP**.
- Attribution multi-touch / funnel → **Deferred**.
- Export CSV/PDF → **Deferred**.
- Per-user visitor tracking lintas link → **Out-of-MVP** (privasi).
- Heatmap jalan/koordinat presisi → **Deferred** (cukup level kota).

## Requirements

| ID | Requirement |
|---|---|
| `R-ANA-01` | The system SHALL record clicks that pass redirect (not `HEAD`/bots). |
| `R-ANA-02` | Recording SHALL be asynchronous and SHALL NOT block the redirect (`R-RED-10`). |
| `R-ANA-03` | IPs SHALL be stored as a truncated HMAC-SHA256, never raw (`PD-07`). |
| `R-ANA-04` | GeoIP SHALL be stored down to city level; coordinates SHALL be rounded to 2 decimals (`PD-07`). |
| `R-ANA-05` | The system SHALL provide daily and monthly aggregations. |
| `R-ANA-06` | Statistics SHALL be filterable per URL and by time range. |
| `R-ANA-07` | A user SHALL only view statistics for URLs they own (`XC-04`). |
| `R-ANA-08` | The viewable data range SHALL be limited by plan retention (`PD-07`). |
| `R-ANA-09` | Raw clicks SHALL be deleted after 90 days; daily aggregates kept for 2 years; monthly aggregates kept permanently. |
| `R-ANA-10` | Premium analytics SHALL be treated as approximate because of `301` caching (`PD-02`). |
| `R-ANA-11` | Statistics queries SHALL NOT cause a full table scan on click data. |
| `R-ANA-12` | The system SHALL provide a clear empty state when no clicks exist yet. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-ANA-01` | Visitor klik link → tercatat | semua |
| `UC-ANA-02` | User melihat ringkasan total & tren | semua |
| `UC-ANA-03` | User melihat statistik satu URL | semua |
| `UC-ANA-04` | User melihat sebaran negara/kota | TBD |
| `UC-ANA-05` | User melihat data di luar retensi plan | Free (ditolak/dipotong) |

## Matriks plan

| Fitur | Free | Premium | Catatan |
|---|---|---|---|
| Total klik & tren | ✓ | ✓ | |
| Top URL | ✓ | ✓ | |
| Referrer / device | ✓ | ✓ | |
| Negara / kota | TBD | ✓ | butuh GeoIP |
| Rentang data | 30 hari | 365 hari | `PD-07` |
| Export | TBD | TBD | Deferred |
| Jumlah URL ber-analytics | TBD | semua | Q-06 |

## Dependensi & data

- Tabel: `short_url_clicks` (hypertable Timescale, `clicked_at`), agregat harian/bulanan via Timescale continuous aggregate (lihat `../domain-model.md`).
- Capability: `redirect-delivery` (pemicu), `plans-entitlements` (retensi), `dashboard-ui` (visualisasi).
- Job: agregasi berkala + cleanup retensi (`PD-06`, `PD-07`).

## Acceptance criteria

- Klik dari bot/`HEAD` tidak menambah data.
- Menghapus data klik karena retensi tidak merusak statistik agregat.
- User tidak bisa membaca data URL milik user lain.
- Dashboard tetap menampilkan angka konsisten saat polling berulang.

## Status & catatan

- Belum ada endpoint analytics, agregasi, maupun job retensi.
- Skema `ShortUrlClick` di repo masih berbeda dari brainstorm (perlu diselaraskan di 0.3 ERD).
- Belum diputuskan: pembatasan jumlah URL ber-analytics untuk Free (Q-06).
