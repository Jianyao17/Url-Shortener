# Capability: `plans-entitlements`

> Status: **Decided** (`PD-09`, `PD-03`, `PD-04`, `PD-07`)
> Actor: user
> Spec OpenSpec: `openspec/specs/plans-entitlements/spec.md`

## Tujuan

Menentukan apa yang boleh dilakukan user berdasarkan plan-nya, tanpa menanam aturan plan di dalam endpoint.

## In scope

- `PlanType` (minimal `Free`, `Premium`) dan `PlanLimits` berbasis konfigurasi.
- Cek kuota URL aktif & total.
- Cek dan increment limit edit bulanan.
- Keputusan redirect (status code, butuh iklan atau tidak).
- Penentuan retensi analytics yang boleh dilihat.
- Penanganan downgrade (grandfathering + grace period).

## Out of scope

- Pembayaran, invoice, proration, subscription lifecycle → **Out-of-MVP**.
- Upgrade mandiri oleh user → **Out-of-MVP** (plan diubah manual dulu).
- Pratinjau harga / halaman pricing dinamis → **Deferred**.
- Admin mengubah plan user lewat UI → **Deferred** (`09-admin-abuse.md`).

## Requirements

| ID | Requirement |
|---|---|
| `R-PLAN-01` | The plan SHALL be represented as `PlanType`, not a `bool IsPremium`. |
| `R-PLAN-02` | All limit values SHALL come from `PlanLimits` configuration, never hardcoded. |
| `R-PLAN-03` | Quota SHALL distinguish **active** and **total** limits (`PD-03`). |
| `R-PLAN-04` | Quota checks SHALL run before creating or restoring a URL. |
| `R-PLAN-05` | Edit limit SHALL be counted per account per month using `user_usage_counters` (`metric = url_edit`) with a row lock (`PD-04`). |
| `R-PLAN-06` | The redirect decision SHALL be produced by a policy service, not by the endpoint (`PD-09`). |
| `R-PLAN-07` | Plans without ads SHALL bypass the ad window check (`IAdGate` no-op). |
| `R-PLAN-08` | Analytics retention SHALL be determined by the plan, not by URL age (`PD-07`). |
| `R-PLAN-09` | Downgrade SHALL use grandfathering plus a 30-day grace period without auto-deactivation (`PD-03`). |
| `R-PLAN-10` | Changing plan configuration SHALL NOT require code changes in endpoints. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-PLAN-01` | Sistem mengecek kuota sebelum membuat URL | semua |
| `UC-PLAN-02` | Sistem menolak edit ke-11 dalam satu bulan | Premium |
| `UC-PLAN-03` | Sistem memutuskan redirect 301/302 + iklan | semua |
| `UC-PLAN-04` | User premium downgrade ke free dengan URL berlebih | Free |
| `UC-PLAN-05` | Sistem membatasi rentang analytics yang boleh dilihat | semua |

## Matriks plan

| Entitlement | Free | Premium | Catatan |
|---|---|---|---|
| URL aktif | 20 | 50 | angka `TBD` final (`PD-03`) |
| URL total (termasuk nonaktif) | 100 | 500 | `TBD` final |
| Custom slug | TBD | TBD | default `PD-05` mengikuti plan |
| Iklan pada redirect | ✓ | ✗ | `PD-01` |
| Status redirect | `302` | `301` | `PD-02` |
| Edit destination / bulan | 0 | 10 | `PD-04` |
| Retensi analytics (hari) | 30 | 365 | `PD-07` |
| Export analytics | TBD | TBD | Deferred |

> Semua angka di atas adalah **default konfigurasi**, bukan kontrak permanen. Mengubah nilai tidak boleh mengubah kode.

## Dependensi & data

- Tabel: `users` (plan), `user_usage_counters(user_id, metric, period_start, value)`. Counter untuk edit memakai metric `url_edit`.
- Service: `IPlanPolicy`, `IQuotaService`, `IEditLimitService`, `IRedirectPolicy`, `IAdGate`, `IAnalyticsRetentionPolicy`.
- Dipakai oleh: `url-management`, `redirect-delivery`, `ads-interstitial`, `analytics`, `dashboard-ui`.

## Acceptance criteria

- Tidak ada literal `20`, `50`, `10`, `301`, atau `302` di dalam handler endpoint.
- Mengubah nilai config plan mengubah perilaku tanpa rebuild logika bisnis.
- Dua request edit bersamaan tidak bisa melewati limit bulanan.

## Status & catatan

- Fondasi wajib dibuat **sebelum** `url-management` dan `redirect-delivery` diimplementasikan.
- Saat scope Free/Premium final, hanya config dan test per plan yang berubah.
