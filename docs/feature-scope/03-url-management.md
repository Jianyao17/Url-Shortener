# Capability: `url-management`

> Status: **Decided** (`PD-03`, `PD-04`, `PD-05`, `PD-06`, `PD-08`)
> Actor: registered user (role `User`; plan Free/Premium) bertindak sebagai **owner** atas short URL miliknya. Owner bukan role/plan.
> Spec OpenSpec: `openspec/specs/url-management/spec.md`

## Tujuan

User mengelola short URL miliknya: membuat, melihat, mengubah tujuan, menonaktifkan, menghapus, dan memulihkan.

## In scope

- Buat short URL dengan kode acak 7 karakter.
- Buat short URL dengan custom slug (plan-dependent).
- Daftar URL dengan pencarian, filter status, dan pagination.
- Detail URL + riwayat perubahan tujuan.
- Edit destination URL (plan-dependent, berbatas bulanan).
- Nonaktifkan / aktifkan URL.
- Soft delete + restore dalam 90 hari.
- Validasi URL tujuan (skema, normalisasi, keamanan dasar).

## Out of scope

- Ganti short code setelah dibuat → **Deferred** (`ShortUrlAlias`, `PD-08`).
- Bulk import / bulk delete → **Deferred**.
- Custom domain per user → **Deferred**.
- QR code → **Deferred**.
- Penjadwalan aktif/nonaktif otomatis → **Deferred**.
- Kolaborasi / multi-owner → **Out-of-MVP**.

## Requirements

| ID | Requirement |
|---|---|
| `R-URL-01` | The user SHALL create a short URL from a valid `http`/`https` URL (`XC-06`). |
| `R-URL-02` | The system SHALL generate a unique 7-character random code and retry up to 3 times on collision. |
| `R-URL-03` | Custom slugs SHALL follow `PD-05` and be available only to plans that allow them. |
| `R-URL-04` | Creation SHALL be rejected with `409` when the active quota is full (`PD-03`). |
| `R-URL-05` | A user SHALL only view and modify URLs they own (`XC-04`). |
| `R-URL-06` | Destination edits SHALL be limited by the monthly account limit (`PD-04`) and recorded in `ShortUrlChange`. |
| `R-URL-07` | The short code SHALL be immutable after creation (`PD-08`). |
| `R-URL-08` | An inactive URL SHALL remain stored and count toward total quota, but free up active quota. |
| `R-URL-09` | Soft delete SHALL free both active and total quota and hide the URL from lists. |
| `R-URL-10` | Restore SHALL be owner-only, reject with `409` when the active quota is full, and bring back changes/clicks (`PD-06`). |
| `R-URL-11` | URLs soft-deleted for more than 90 days SHALL be permanently deleted together with their history (`PD-06`). |
| `R-URL-12` | Every change affecting a redirect SHALL invalidate the cached short code. |
| `R-URL-13` | The URL list SHALL support pagination and SHALL NOT load all data at once. |
| `R-URL-14` | A short code SHALL remain reserved while its row exists (including soft-deleted); after permanent deletion it MAY be reused (no tombstone). |

## Use case

| ID | Use case | Plan |
|---|---|---|
| `UC-URL-01` | Buat short URL dengan kode acak | semua |
| `UC-URL-02` | Buat short URL dengan custom slug | TBD (Premium) |
| `UC-URL-03` | Lihat daftar & cari URL | semua |
| `UC-URL-04` | Edit destination URL | Premium |
| `UC-URL-05` | Nonaktifkan / aktifkan URL | semua |
| `UC-URL-06` | Hapus URL (soft delete) | semua |
| `UC-URL-07` | Pulihkan URL terhapus | semua |
| `UC-URL-08` | Lihat riwayat perubahan tujuan | Premium |

## Matriks plan

| Fitur | Free | Premium | Catatan |
|---|---|---|---|
| Buat URL kode acak | ✓ | ✓ | kuota 20 / 50 |
| Custom slug | TBD | TBD | `PD-05`; default Premium |
| Edit destination | ✗ | ✓ | 10x/bulan total akun |
| Riwayat perubahan | TBD | ✓ | |
| Aktif / nonaktif | ✓ | ✓ | |
| Soft delete + restore | ✓ | ✓ | 90 hari |
| Bulk import | Deferred | Deferred | |
| Ganti short code | ✗ | ✗ | butuh `ShortUrlAlias` |

## Dependensi & data

- Tabel: `short_urls`, `short_url_changes`.
- Capability: `authentication` (identitas user/owner), `plans-entitlements` (kuota, limit edit, custom slug), `redirect-delivery` (invalidasi cache).
- Cache: `HybridCache`/Redis key per short code.

## Acceptance criteria

- Semua `R-URL-*` punya scenario lulus di spec OpenSpec.
- Kuota, limit edit, dan aturan slug diuji per plan (Free & Premium) tanpa duplikasi kode.
- URL nonaktif tidak bisa diakses publik, tetapi tetap muncul di daftar dengan status jelas.
- Restore mengembalikan URL yang dapat langsung redirect tanpa restart aplikasi.

## Status & catatan

- Endpoint `POST /api/v1/shorten` sudah ada, tetapi belum memakai kuota, plan, maupun custom slug.
- Belum diputuskan: apakah Free boleh menghapus permanen sebelum 90 hari (Q-03).
- Unique short code global tanpa tombstone: setelah hard delete, kode secara teknis bisa dipakai lagi (tradeoff diterima, lihat `../domain-model.md`).
