# Capability: `settings-profile`

> Status: **Draft**
> Actor: user
> Spec OpenSpec: `openspec/specs/settings-profile/spec.md`

## Tujuan

User mengelola profil, kredensial, preferensi tampilan, dan melihat status plan serta pemakaian kuota.

## In scope

- Lihat profil (nama, email, plan, tanggal bergabung).
- Ubah nama tampilan.
- Ubah password (dengan verifikasi password lama).
- Preferensi timezone (default `Asia/Jakarta`, `PD-04`).
- Preferensi tema (light/dark).
- Ringkasan pemakaian: URL aktif/total, edit bulan ini.
- Informasi plan dan cara upgrade (tanpa alur pembayaran).

## Out of scope

- Ganti email → **Deferred** (butuh verifikasi).
- Hapus akun mandiri → **Deferred**.
- Upload avatar → **Deferred** (pakai inisial).
- Pembayaran/upgrade mandiri → **Out-of-MVP**.
- Pengaturan notifikasi email → **Deferred**.
- Manajemen sesi/device → **Deferred**.

## Requirements

| ID | Requirement |
|---|---|
| `R-SET-01` | A user SHALL view their profile and plan. |
| `R-SET-02` | A user SHALL change their display name with length validation. |
| `R-SET-03` | A password change SHALL require the current valid password. |
| `R-SET-04` | The new password SHALL meet Identity policy and be entered twice for confirmation. |
| `R-SET-05` | A user SHALL choose a timezone; the default is `Asia/Jakarta` (`PD-04`). |
| `R-SET-06` | The timezone SHALL affect the monthly edit-limit period calculation. |
| `R-SET-07` | A user SHALL choose light/dark theme and the preference SHALL be persisted. |
| `R-SET-08` | The page SHALL show active/total quota usage and edits used this month. |
| `R-SET-09` | The page SHALL show the current plan and its limits from configuration (`PD-09`). |
| `R-SET-10` | Usage data SHALL come from the same service that enforces limits, not a separate calculation. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-SET-01` | User melihat profil & plan | semua |
| `UC-SET-02` | User mengubah nama | semua |
| `UC-SET-03` | User mengganti password | semua |
| `UC-SET-04` | User mengubah timezone | semua |
| `UC-SET-05` | User melihat pemakaian kuota | semua |
| `UC-SET-06` | User melihat perbandingan plan | semua |

## Matriks plan

| Fitur | Free | Premium | Catatan |
|---|---|---|---|
| Lihat profil | ✓ | ✓ | |
| Ubah nama | ✓ | ✓ | |
| Ubah password | ✓ | ✓ | |
| Ubah timezone | ✓ | ✓ | |
| Ubah tema | ✓ | ✓ | |
| Lihat pemakaian kuota | ✓ | ✓ | |
| Ganti email / hapus akun | Deferred | Deferred | |

## Dependensi & data

- Tabel: `users` (+ `TimeZoneId`, `DisplayName` bila ditambahkan).
- Capability: `authentication` (kredensial), `plans-entitlements` (kuota, limit), `dashboard-ui` (layout, tema).

## Acceptance criteria

- Perubahan timezone langsung memengaruhi periode `user_usage_counters` berikutnya tanpa mengubah data historis.
- Angka pemakaian di settings sama dengan angka yang dipakai saat penolakan kuota.
- Ganti password tidak menghapus token aktif secara otomatis (perilaku harus eksplisit).

## Status & catatan

- Halaman Settings belum ada di repo (baru route placeholder).
- Belum diputuskan: apakah ganti password mencabut semua token (butuh refresh token/revocation, `01-authentication.md`).
