# AGENTS.md — Panduan Kerja Repo URL Shortener

Dokumen ini menjelaskan struktur proyek, sumber kebenaran dokumen, alur kerja produk → kontrak → implementasi, serta konvensi commit. Baca ini dulu sebelum mengubah dokumen atau kode.

## 1. Ringkasan proyek

URL Shortener dengan:

- **Backend:** .NET 10 Minimal API, ASP.NET Core Identity, Entity Framework Core, PostgreSQL + TimescaleDB, Redis/HybridCache, Aspire, OpenAPI/Scalar.
- **Frontend:** Vue 3 + TypeScript + Vite + Pinia + Vue Router + Vitest, design token CSS tanpa Tailwind.
- **Arsitektur:** Vertical Slice Architecture (VSA); aturan plan/entitlement lewat policy + konfigurasi, bukan hardcode di endpoint.
- **Status proyek:** masih pondasi. Fase 0 (keputusan produk, kontrak API, ERD) sudah selesai; fase implementasi mengikuti `docs/pre-development-plan.md`.

## 2. Sumber kebenaran dokumen

Baca dan update sesuai peran masing-masing. Jangan menduplikasi isi satu dokumen ke dokumen lain.

| Dokumen | Peran |
|---|---|
| `docs/pre-development-plan.md` | Roadmap, checklist (`P0-xx`, `P1-xx`, …), gate/DoD tiap fase. Update status checklist saat item selesai. |
| `docs/decisions.md` | Log keputusan produk (`PD-xx`). Keputusan final dicatat di sini; tidak ada dokumen ADR terpisah. Perubahan = revisi di dokumen ini. |
| `docs/feature-scope/00-README.md` + `01-…` s/d `09-…` | Katalog capability: in/out of scope, requirements, use case, matriks plan, status (`Decided`/`Draft`/`Deferred`/`Out-of-MVP`). |
| `docs/api-contract.md` | Kontrak API v1 (draft): endpoint, auth, ProblemDetails, redirect, observability target. |
| `docs/domain-model.md` | ERD & skema final draft: tabel, kolom, index, Timescale continuous aggregate, keputusan rekonsiliasi skema. |
| `docs/brainstorming.md` | Referensi historis hasil brainstorming awal. **Bukan sumber kebenaran** jika berbeda dengan dokumen di atas. |
| `openspec/` | Belum di-scaffold. Peta capability → `openspec/specs/<capability>/spec.md` ada di `feature-scope/00-README.md`. |

### Konvensi dokumen

- **Bahasa:** dokumen ditulis Bahasa Indonesia, kecuali bagian **Requirements** di file capability yang ditulis Bahasa Inggris.
- **ID requirement:** `R-<CAP>-nn` (contoh `R-URL-03`); use case `UC-<CAP>-nn` (contoh `UC-URL-02`); keputusan produk `PD-xx`. ID stabil — jangan pakai ulang ID yang sudah dihapus.
- **Scope Free/Premium belum final:** gunakan `TBD` di matriks plan, bukan `✗`, dan taruh aturan plan di konfigurasi/policy (`PD-09`).
- **Tidak menduplikasi PD:** dokumen capability/kontrak cukup merujuk `→ PD-xx`.
- **Status capability:** `Decided`, `Draft`, `Deferred`, `Out-of-MVP`.
- **Role vs plan vs owner:** role = `User`/`Admin`; plan = `Free`/`Premium`; owner = user pemilik resource (`UserId`), bukan role/plan.
- **PII/keamanan:** IP tidak disimpan mentah (HMAC), GeoIP level kota, tanpa token/password/email di log. Lihat `PD-07` dan `docs/api-contract.md` §6.

## 3. Alur kerja sesi baru

1. Baca `AGENTS.md` ini, lalu `docs/pre-development-plan.md`, `docs/decisions.md`, `docs/feature-scope/00-README.md`, `docs/api-contract.md`, dan `docs/domain-model.md` sesuai area tugas.
2. Tentukan item/fase yang dikerjakan di `docs/pre-development-plan.md`. Jangan mulai fitur produk sebelum gate Fase 0, 2, 3, dan 5 terpenuhi (lihat bagian gate di plan).
3. Jika ada **keputusan produk/arsitektur baru**:
   - catat sebagai `PD-xx` baru atau revisi di `docs/decisions.md`;
   - update `docs/pre-development-plan.md` (centang + ringkasan);
   - update `docs/feature-scope/<capability>.md` bila scope/requirement/use case berubah;
   - update `docs/api-contract.md` bila endpoint/error/auth/redirect berubah;
   - update `docs/domain-model.md` bila skema/ERD berubah.
4. Jika mengubah **endpoint/perilaku**:
   - mulai dari kontrak di `docs/api-contract.md`, lalu implementasi backend/frontend, test, observability.
   - jaga requirement ID dan status capability tetap sinkron.
5. Jika mengubah **skema**:
   - ikuti `docs/domain-model.md`: C# `PascalCase`, DB `snake_case`, `timestamptz` UTC, soft delete `deleted_at`, ID click `long`/`bigint`, short code global unique.
   - update ERD + migrasi + test.
6. Setelah selesai, update checklist/DoD terkait dan pastikan tidak ada dokumen yang saling bertentangan.

## 4. Status keputusan penting (ringkas)

- **Auth & session:** `Decided` (`PD-10`): access token 15 menit, refresh token 30 hari dirotasi + hash, cookie HttpOnly, email confirmation 24 jam, reset password 1 jam, Google OAuth ID token + auto-link email verified, link/unlink Google Settings Deferred. Plan disimpan sebagai kolom `plan_type` di tabel `users` (custom `User : IdentityUser<Guid>`), bukan role/claim.
- **API:** resource `short-urls`; error RFC 9457 (`type: about:blank` + `code` stabil); idempotency `Idempotency-Key`; redirect publik di root `/{shortCode}`, iklan di `/ads/{shortCode}`.
- **Analytics:** Timescale continuous aggregate; endpoint analytics dipisah per bentuk query dan menerima filter `urlId?`.
- **Schema:** `short_url_changes` tanpa kolom short code; counter limit generik `user_usage_counters`; `short_url_clicks` PK komposit `(id, clicked_at)`.
- **Auth link/unlink Google Settings:** tetap `Deferred`.
- **ADR:** tidak dibuat.

## 5. Perintah verifikasi umum

Backend:

```bash
dotnet build Url-Shortener.sln
```

Frontend (di `src/Url-Shortener.WebApp`):

```bash
npm install
npm run type-check
npm run lint
npm run test:unit
npm run build
```

Sesuaikan dengan tooling yang tersedia; jangan menambah dependency tanpa alasan.

## 6. Git & commit

- Commit message memakai **Conventional Commits** dalam bahasa Inggris, mengikuti riwayat repo:
  - `feat(api): ...`, `fix(webapp): ...`, `docs: ...`, `chore(deps): ...`, `style(...): ...`, `test(...): ...`
- Scope yang umum: `api`, `webapp`, `docs`, `infra`, `deps`.
- Jangan commit tanpa diminta user. Saat diminta, buat commit atomik per perubahan logis dan pastikan tidak ada secret/artefak build yang ikut.
- Jangan mengubah riwayat commit yang sudah ada (`amend`/`reset`) kecuali diminta eksplisit.
