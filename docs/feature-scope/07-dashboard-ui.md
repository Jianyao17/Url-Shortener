# Capability: `dashboard-ui`

> Status: **Draft**
> Actor: user
> Spec OpenSpec: `openspec/specs/dashboard-ui/spec.md`

## Tujuan

Menyediakan shell aplikasi dashboard yang konsisten: layout, navigasi, routing, tema, dan pola state — sebagai wadah bagi capability domain.

## In scope

- `DashboardLayout` (sidebar, header, content) dan `PublicLayout`, `AuthLayout`.
- Menu sidebar dari satu sumber (`sidebar.menu.ts`).
- Routing bertingkat + `meta.requiresAuth` + guard.
- Tema light/dark dengan class `.dark` di `<html>`.
- Design tokens dan komponen primitif (`Button`, `InputField`, `Table`, `MetricCard`, `ChartCard`).
- Pola state: loading, empty, error, skeleton.
- Responsif: sidebar collapse/overlay, grid chart tidak terpotong.

## Out of scope

- Isi halaman analytics → milik `analytics`.
- Isi halaman daftar URL → milik `url-management`.
- Isi halaman settings → milik `settings-profile`.
- Tema `system` (3-state) → **Out-of-MVP**.
- Tailwind / UI framework eksternal → **Out-of-MVP** (CSS global + token).
- Realtime refresh → **Out-of-MVP** (polling).
- i18n multi-bahasa → **Deferred** (UI Bahasa Indonesia).

## Requirements

| ID | Requirement |
|---|---|
| `R-UI-01` | The dashboard SHALL use a single layout shell for all authenticated pages. |
| `R-UI-02` | Sidebar menu items SHALL come from a single data source, not duplicated per page. |
| `R-UI-03` | Protected routes SHALL redirect users without a token to the login page. |
| `R-UI-04` | Themes SHALL be light/dark only and persisted across sessions. |
| `R-UI-05` | All colors, radii, and typography SHALL use design tokens, not literal values. |
| `R-UI-06` | Every data view SHALL have loading, empty, and error states (`XC-10`). |
| `R-UI-07` | The sidebar SHALL auto-collapse at 768–1024px and become an overlay below 768px. |
| `R-UI-08` | Charts SHALL have an explicit height and SHALL NOT be clipped inside the grid. |
| `R-UI-09` | A `401` API response SHALL trigger logout and redirect to login. |
| `R-UI-10` | Pages SHALL use lazy imports to keep the initial bundle small. |
| `R-UI-11` | No sample or fake data SHALL be shown when the API fails. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-UI-01` | User login lalu masuk dashboard | semua |
| `UC-UI-02` | User berpindah menu tanpa reload penuh | semua |
| `UC-UI-03` | User mengganti tema | semua |
| `UC-UI-04` | User membuka dashboard di ponsel | semua |
| `UC-UI-05` | Token kedaluwarsa saat memakai dashboard | semua |

## Matriks plan

| Fitur | Free | Premium | Catatan |
|---|---|---|---|
| Dashboard shell | ✓ | ✓ | |
| Menu analytics | ✓ | ✓ | isi dibatasi retensi |
| Menu settings | ✓ | ✓ | |
| Banner over-quota | ✓ | ✗ | saat downgrade (`PD-03`) |
| Badge plan | ✓ | ✓ | |

## Dependensi & data

- Capability: `authentication` (guard, 401), `analytics` & `url-management` (isi halaman), `plans-entitlements` (badge plan, banner kuota).
- Frontend: `src/layouts/`, `src/components/`, `src/router/`, `src/stores/theme.store.ts`.

## Acceptance criteria

- Semua route dashboard hanya bisa diakses dengan token valid.
- Tidak ada komponen yang meng-hardcode warna di luar token.
- Layout tidak menyebabkan scroll ganda atau chart berukuran 0.
- Perpindahan tema tidak memuat ulang halaman.

## Status & catatan

- Fondasi sudah ada di repo (layout, sidebar, tema, chart, table).
- Halaman Analytics/Reports/Settings masih placeholder; pengisian mengikuti capability masing-masing.
- Perlu keputusan kecil: apakah menu `Reports` dipertahankan atau digabung ke `analytics`.
