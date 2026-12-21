# Capability: `admin-abuse`

> Status: **Deferred** — tidak dikerjakan pada MVP
> Actor: admin (internal)
> Spec OpenSpec: belum dibuat

## Tujuan

Menangani penyalahgunaan short link: laporan, peninjauan, pemblokiran, dan penghapusan paksa.

## In scope (saat diaktifkan)

- Laporan publik terhadap short URL (alasan + catatan).
- Daftar laporan dengan status (baru, ditinjau, selesai).
- Peninjauan oleh admin: lihat detail URL, histori, pemilik.
- Tindakan: blokir short code, nonaktifkan, hapus paksa, tandai aman.
- Audit log tindakan admin.
- Denylist domain tujuan yang berbahaya.

## Out of scope

- Deteksi otomatis malware/phishing real-time → **Deferred** (integrasi Safe Browsing di `XC-06`).
- Manajemen user penuh (reset password, ubah plan) → **Deferred**.
- Dashboard metrik platform → **Deferred**.
- Moderasi konten slug (profanity) → sudah di `PD-05` sebagai denylist.

## Requirements (draf, belum disetujui)

| ID | Requirement |
|---|---|
| `R-ADM-01` | A visitor SHALL be able to report a short URL without logging in. |
| `R-ADM-02` | Reports SHALL be rate limited to prevent spam. |
| `R-ADM-03` | An admin SHALL see the report queue with statuses. |
| `R-ADM-04` | An admin SHALL be able to block a short code so redirects stop. |
| `R-ADM-05` | Admin actions SHALL be recorded in an audit log (who, when, reason). |
| `R-ADM-06` | The owner of a blocked URL SHALL see the status and reason in the dashboard. |
| `R-ADM-07` | Only the `Admin` role SHALL access admin endpoints (`403` for others). |

## Use case

| ID | Use case |
|---|---|
| `UC-ADM-01` | Visitor melaporkan link |
| `UC-ADM-02` | Admin meninjau laporan |
| `UC-ADM-03` | Admin memblokir link |
| `UC-ADM-04` | Pemilik melihat link diblokir |

## Matriks plan

| Fitur | Free | Premium | Catatan |
|---|---|---|---|
| Melaporkan link | ✓ | ✓ | berlaku untuk semua |
| Banding pemblokiran | TBD | TBD | |

## Dependensi & data

- Tabel baru: `abuse_reports`, `admin_audit_log` (belum ada).
- Capability: `authentication` (role Admin), `url-management` (status blokir), `redirect-delivery` (penolakan redirect).

## Acceptance criteria (draf)

- Link yang diblokir tidak bisa redirect dan menampilkan `410`.
- Tidak ada tindakan admin tanpa jejak audit.
- Endpoint admin tidak dapat diakses role lain.

## Status & catatan

- Ditunda sampai ada kebutuhan nyata dan role admin tersedia (Q-07).
- Jika MVP membutuhkan penanganan abuse, lakukan manual di database dan catat di sini.
