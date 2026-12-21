# Capability: `authentication`

> Status: **Decided** (`PD-10`, `PD-09`)
> Actor: visitor (belum login), user, admin
> Keputusan terkait: `PD-10` (auth & session), `PD-09` (plan melekat pada user)
> Spec OpenSpec: `openspec/specs/authentication/spec.md`

## Tujuan

Mengelola identitas user: pendaftaran, verifikasi email, login, pemulihan akses, Google OAuth, token akses/refresh, dan identifikasi pemilik resource.

## In scope

- Register dengan email + password.
- Email confirmation via link.
- Password reset via email (lupa password).
- Login → `accessToken` (JWT) + `refreshToken`.
- Refresh token rotation dan pencabutan token.
- Google OAuth backend (login / daftar dengan akun Google).
- Logout (cabut refresh token + hapus token di client).
- `GET /me` → profil dari claims.
- Role dasar (`User`, `Admin`) dan plan default saat registrasi.
- Proteksi endpoint dengan JWT.

## Out of scope

- Link/unlink akun Google dari settings → **Deferred**.
- 2FA → **Deferred**.
- Hapus akun mandiri → **Deferred**.
- Manajemen sesi/device → **Deferred**.
- Manajemen user oleh admin → lihat `09-admin-abuse.md`.

## Requirements

| ID | Requirement |
|---|---|
| `R-AUTH-01` | System SHALL register a user with a unique email and a password that meets Identity policy. |
| `R-AUTH-02` | System SHALL reject registration with an already registered email (`409`). |
| `R-AUTH-03` | Login SHALL return an access token and refresh token when credentials are valid, and `401` otherwise. |
| `R-AUTH-04` | A new user SHALL automatically receive the `User` role and the `Free` plan. |
| `R-AUTH-05` | Logout SHALL revoke the active refresh token and remove tokens on the client. |
| `R-AUTH-06` | `GET /me` SHALL return identity, role, and plan from claims or database. |
| `R-AUTH-07` | Protected endpoints SHALL reject requests without a valid JWT with `401`. |
| `R-AUTH-08` | System SHALL store passwords only as hashes (handled by ASP.NET Identity). |
| `R-AUTH-09` | Login, register, refresh, and password reset SHALL be rate limited to prevent brute force and abuse. |
| `R-AUTH-10` | System SHALL issue a 15-minute access token and a 30-day rotating refresh token stored only as a hash. |
| `R-AUTH-11` | Reuse of a revoked or already-rotated refresh token SHALL revoke all active tokens for that user. |
| `R-AUTH-12` | Registration SHALL send a single-use, 24-hour confirmation link to the email; an unconfirmed account SHALL NOT access protected endpoints. |
| `R-AUTH-13` | Password reset SHALL send a single-use, 1-hour link to the email and SHALL NOT reveal whether the email exists. |
| `R-AUTH-14` | Successful password reset SHALL revoke all active refresh tokens for that user. |
| `R-AUTH-15` | Google OAuth SHALL link to an existing account by verified email or create a new `User` with the `Free` plan. |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-AUTH-01` | Visitor mendaftar akun baru | semua |
| `UC-AUTH-02` | User memverifikasi email lewat link konfirmasi | semua |
| `UC-AUTH-03` | User login dan mendapat token | semua |
| `UC-AUTH-04` | User lupa password dan reset lewat email | semua |
| `UC-AUTH-05` | User membuka aplikasi dengan token tersimpan | semua |
| `UC-AUTH-06` | Client memperbarui access token memakai refresh token | semua |
| `UC-AUTH-07` | User login atau daftar dengan Google | semua |
| `UC-AUTH-08` | User logout | semua |

## Matriks plan

| Fitur | Free | Premium | Catatan |
|---|---|---|---|
| Register / login / logout | ✓ | ✓ | |
| Refresh token (rotation + revoke) | ✓ | ✓ | |
| Verifikasi email | ✓ | ✓ | |
| Lupa / reset password | ✓ | ✓ | |
| Login Google | ✓ | ✓ | |
| Jumlah akun per email | 1 | 1 | |

## Dependensi & data

- Tabel: `users` (custom `User : IdentityUser<Guid>`, termasuk kolom `plan_type`), `roles`, `user_roles`, `user_claims`, `role_claims`, `user_logins`, `user_tokens`, `refresh_tokens` (baru, detail di 0.3 ERD).
- Plan disimpan sebagai kolom domain di tabel `users`; bukan role dan bukan claim. Pengecekan otoritatif tetap membaca DB/policy.
- Dipakai oleh: semua capability yang butuh identitas (`url-management`, `analytics`, `settings-profile`, `plans-entitlements`).
- Konfigurasi: `Config/JwtConfig.cs`, `Config/IdentityConfig.cs`, konfigurasi email sender & Google OAuth.
- Pengiriman email: abstraksi `IEmailSender`; provider konkret dipilih saat implementasi (`PD-10`).

## Acceptance criteria

- Register → verifikasi email → login → akses endpoint terproteksi berhasil dalam satu alur.
- Refresh token berputar setiap dipakai; token lama yang dipakai ulang mencabut seluruh sesi user.
- Email duplikat, password salah, token kedaluwarsa, dan token tidak valid menghasilkan kode error yang konsisten (`XC-09`).
- Reset password tidak membocorkan apakah email terdaftar, dan mencabut semua refresh token setelah berhasil.
- Login Google dengan email yang sudah terdaftar menautkan akun, bukan membuat duplikat.
- Tidak ada endpoint yang mengembalikan password hash atau refresh token mentah.

## Status & catatan

- **Decided** — keputusan final ada di `PD-10`; `Q-08` ditutup.
- Sebagian sudah ada di repo (`register`, `login`, `logout`, `me`); refresh token, verifikasi email, reset password, dan Google OAuth belum ada.
- Provider email konkret dipilih saat implementasi lewat abstraksi `IEmailSender`.
- Link/unlink Google dari Settings tetap Deferred.
- Saat `admin-abuse` dikerjakan, role `Admin` harus sudah terdefinisi di sini.
