# Rekonstruksi Brainstorming URL Shortener

> Sumber: export ChatGPT (`ChatGPT-Conversation.zip`), 3 thread:
> 1. **Stack ASP.NET dibandingkan MERN** — 7 Okt–15 Nov 2025 (hanya turn 23+ yang relevan untuk URL Shortener; turn 1–22 tentang proyek lain).
> 2. **Setup project Vue TypeScript** — 23 Nov 2025.
> 3. **Membangun Design System** — 25–30 Des 2025.
>
> Dokumen ini memisahkan **keputusan yang benar-benar dipilih/ditetapkan user** dari **usulan ChatGPT yang tidak diadopsi**.

---

## 1. Produk & Aturan Domain

Dari `URL Shortener Project.txt`:

- Dashboard analytics per pengguna + manajemen daftar URL (lihat statistik dan performa).
- Dua domain:
  - `tron.net` (domain utama): API, redirect, halaman iklan Vue (Google Ads).
  - `app.tron.net` (dashboard): Vue SPA yang memakai API.
- Tema visual: **TRON Ares**.
- Batasan fitur per level pengguna:

| Level | Short code | Iklan / redirect | Redirect status | Edit | Limit aktif |
|---|---|---|---|---|---|
| **Free** | Random | Kunjungan pertama menampilkan iklan + hitung mundur 15 menit; kunjungan berikutnya dalam 15 menit langsung redirect; setelah 15 menit iklan muncul lagi | **302** (temporary) | — | **20** short URL aktif |
| **Premium** | Custom slug (yang tersedia) | Tanpa iklan saat kunjungan pertama | **301** (permanent) | Maks **10x/bulan** | **50** short URL aktif |

> Detail teknis mekanisme iklan + countdown 15 menit (cookie/Redis key per visitor, halaman iklan Vue, dsb.) **belum pernah dirancang mendalam** di ketiga thread — masih open item.

---

## 2. Keputusan Arsitektur & Stack (Final)

| Topik | Keputusan |
|---|---|
| Backend | **ASP.NET Core / .NET 10**, Minimal API |
| Database | **PostgreSQL + TimescaleDB** (ekstensi time-series untuk klik) |
| Cache | **Redis** (distributed cache / HybridCache) |
| Orkestrasi lokal | **.NET Aspire** (AppHost + ServiceDefaults) |
| Arsitektur API | **Vertical Slice Architecture** |
| Struktur project | Monorepo di bawah `src/` |
| Pemisahan project | `Core` = gabungan Domain + Application; **Infrastructure digabung ke API/desktop** (bukan project terpisah) karena implementasi tiap target berbeda |
| Frontend | **Vue 3 + TypeScript + Vite + Pinia + Vue Router 4 + Vitest** |
| Styling | **CSS biasa, satu file CSS global, tanpa Tailwind** |
| UI kit | **Iconify** (`@iconify/vue`), design tokens dari **Lunacy** |
| Chart | **ECharts + vue-echarts** |
| Auth | ASP.NET Identity + **custom JWT endpoint** (register/login/logout) |
| Config | Folder `Config` di-autoload via konvensi (`AddAllConfigs`); secret lewat environment |
| Versioning | SemVer + Conventional Commits |
| Native AOT | Diinginkan sebagai arah optimalisasi (status repo saat ini `PublishAot=false`) |
| Storage file | Abstraksi vendor-lock-free |
| Ekstraksi modul nanti | Bisa dipecah via `git filter-repo` / submodule / NuGet internal |
| Observability | **OpenTelemetry** untuk aksi user, exception, dan observability level tinggi |

### Yang ditolak / tidak jadi dipakai
- **MERN** — tidak dipilih; user memilih ASP.NET Core.
- **Tailwind CSS** — ditolak, user minta CSS biasa satu file.
- **MongoDB** — ditolak; user memilih PostgreSQL + Timescale.
- **Dua tabel terpisah auto vs custom** — ditolak; tetap satu tabel `short_urls`.
- **Partisi tabel by `is_custom`** — hanya usulan, tidak diadopsi.
- **SignalR untuk realtime dashboard** — ditolak.
- **Redis Streams / Kafka / NATS / gRPC stream** — dieksplorasi, tidak dipilih untuk analytics utama.
- **Mode tema 3-state (`light/dark/system`)** — ditolak; hanya light/dark.
- **`url_hash` SHA256, kolom `is_custom`, `expires_at`, `click_count`** — usulan awal, tidak ada di skema final.

---

## 3. Backend

### 3.1 Struktur & Endpoint
- Monorepo `src/`: `Url-Shortener.WebAPI`, `Url-Shortener.AppHost`, `Url-Shortener.ServiceDefaults`, `Url-Shortener.WebApp`.
- API versioning via URL segment (`/api/v{version:apiVersion}`) dengan `Asp.Versioning`.
- OpenAPI + Scalar.
- Validasi request Minimal API memakai `.WithParameterValidation()` (MinimalApis.Extensions).

Endpoint yang sudah ada di repo:
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login` → mengembalikan `accessToken` JWT
- `POST /api/v1/auth/logout` → instruksi hapus token di client
- `GET /api/v1/auth/me` → profil dari claims JWT
- `POST /api/v1/shorten` → buat short code (random)
- `GET /{shortCode}` → redirect 302 sementara (belum membedakan free/premium & iklan)

Belum ada: refresh token, email confirmation mail flow, Google OAuth backend, custom slug, edit short URL, kuota/limit level user, endpoint analytics, cleanup 90 hari.

### 3.2 Auth
- `User : IdentityUser<Guid>`, `UserRole : IdentityRole<Guid>`.
- Tabel Identity **tanpa prefix `AspNet`** (dihapus di `OnModelCreating`).
- `AddIdentityApiEndpoints<User>()` + `AddEntityFrameworkStores` + `AddDefaultTokenProviders`.
- Login pakai `UserManager` + `SignInManager.CheckPasswordSignInAsync`, lalu `JwtIdentityService.GenerateJwtToken`.
- Konfigurasi JWT & Identity di `Config/JwtConfig.cs`, `Config/IdentityConfig.cs`, di-load via `AddAllConfigs` (reflection/konvensi).
- Secret disimpan di environment / user secrets; `appsettings.example.json` tersedia.

### 3.3 Short URL & Redirect
- Generate short code: 7 karakter alphanumeric `[a-zA-Z0-9]` (di diskusi disarankan Base62/NanoID 4–10 karakter; final repo 7).
- Simpan ke `ShortUrls`, cache ke `HybridCache` (Redis); redirect lookup lewat cache dulu.
- Retry maksimal 3x bila bentrok (unique short code).
- Rencana free/premium: free 302 + interstitial ads 15 menit; premium 301 + custom slug. Belum diimplementasikan.
- Validasi URL: `Uri.TryCreate` / `IsWellFormedUriString`, hanya http/https; direkomendasikan juga normalisasi, Google Safe Browsing/URLHaus/PhishTank (dengan cache Redis), rate limiting, CSP, audit log. **Belum diimplementasikan di repo**.

### 3.4 Aspire & Deploy
- Aspire dipakai untuk orkestrasi lokal Postgres, Redis, API, frontend.
- Usulan: export ke docker-compose untuk deployment — belum dikonfirmasi/dikerjakan.

---

## 4. Model Data (Final)

Skema final yang ditetapkan user (turn 105), plus tabel Identity:

### `short_urls`
| Kolom | Tipe | Catatan |
|---|---|---|
| `id` | uuid PK | Guid |
| `user_id` | uuid FK → users.id | pemilik |
| `short_code` | varchar(32) | unique, dipakai resolusi redirect |
| `original_url` | text | TOAST-compressed di Postgres |
| `is_active` | boolean | default true |
| `created_at` | timestamp | |
| `updated_at` | timestamp | acuan `reference_at` klik |
| `deleted_at` | timestamp nullable | soft delete |

### `short_url_changes`
| Kolom | Tipe | Catatan |
|---|---|---|
| `id` | uuid PK | |
| `user_id` | uuid FK → users.id | |
| `short_url_id` | uuid FK → short_urls.id | |
| `short_code_before` / `short_code_after` | varchar(32) | audit perubahan |
| `original_url_before` / `original_url_after` | text | audit perubahan |
| `created_at` | timestamp | |

### `short_url_clicks`
| Kolom | Tipe | Catatan |
|---|---|---|
| `id` | bigserial PK | long, volume tinggi |
| `user_id` | uuid FK → users.id | |
| `short_url_id` | uuid FK → short_urls.id | |
| `reference_at` | timestamp | snapshot `short_urls.updated_at` saat klik (relasi logis, bukan FK) |
| `ip_address` | inet / string | |
| `user_agent` | text | |
| `country` | varchar(64) | hasil GeoIP |
| `clicked_at` | timestamp | time dimension TimescaleDB |

### Tabel ASP.NET Identity
`users`, `roles`, `user_roles`, `user_claims`, `role_claims`, `user_logins`, `user_tokens` (prefix `AspNet` dihapus), plus kolom tambahan `created_at`, `updated_at` pada `users`.

### Relasi & Aturan
- User 1:N ShortUrl, ShortUrlChange, ShortUrlClick.
- ShortUrl 1:N ShortUrlChange (cascade delete).
- ShortUrl 1:N ShortUrlClick (cascade delete).
- **Soft delete** pada `ShortUrl` (`DeletedAt`, global query filter, `SoftDeleteInterceptor`).
- **Retensi 90 hari**: jika `deleted_at` > 90 hari dan tidak di-restore, hapus permanen short URL beserta `short_url_changes` dan `short_url_clicks` (usulan: background job harian `BackgroundService` / Quartz). **Belum ada job di repo.**
- Short code yang sudah dihapus tidak dipakai ulang (mencegah konflik & histori).
- `reference_at` adalah relasi logis ke versi `updated_at`; alternatif `change_id` FK ke `short_url_changes` diusulkan tapi **tidak dipilih**.
- Edit short code/long URL dicatat sebagai baris baru di `short_url_changes`; short code immutable / edit long URL opsional masih perdebatan konsep, tetapi produk menetapkan premium boleh edit short URL maks 10x/bulan.

### Index & Timescale
- Filtered index `DeletedAt IS NULL` pada ketiga tabel (sempat gagal karena kolom belum ada saat migrasi; solusi: pisahkan migrasi tabel dan migrasi index — di repo sudah ada `FixSoftDeleteIndexes`).
- Index yang direkomendasikan: `short_code` (unique), `user_id`, `short_url_id`, `clicked_at`, `reference_at`.
- `short_url_clicks` dijadikan **TimescaleDB hypertable** dengan `clicked_at` sebagai time dimension.
- Untuk heatmap peta (usulan lanjutan): tambah `city`, `latitude`, `longitude` (GeoIP MaxMind GeoLite2-City), lalu render ECharts geo heatmap / Leaflet.heat. **Belum masuk skema final/repo.**

### Analytics
- Data klik mentah di `short_url_clicks`; dashboard butuh agregasi (harian/mingguan/bulanan) dan query partial update dengan parameter `?since=`.
- Opsi penyimpanan agregat (tabel `AggregatedStats` / Timescale continuous aggregate) dibahas, belum ditetapkan sebagai tabel final.
- Keputusan final (turn 81): **OpenTelemetry** untuk aksi user/exception/observability; **analytics dashboard** memakai **PostgreSQL/Timescale + Redis + HTTP endpoint polling** (frontend polling tiap 10–30 detik), **tanpa SignalR**.
- Data yang divisualisasikan: total klik, klik unik, tren klik per waktu, top URL, referrer, device, negara/kota (heatmap), aktivitas/audit, penggunaan vs limit.

---

## 5. Frontend — Setup & Tema

### 5.1 Stack
- Vue 3, TypeScript, Vite, Pinia, Vue Router 4, Vitest, ESLint + Prettier.
- Dependensi (terpasang di repo): `axios`, `qs`, `@vueuse/core`, `@iconify/vue`, `echarts`, `vue-echarts`, `pinia`, `vue-router`.
- Path alias `@` → `src/`.
- Struktur folder: `api/`, `components/` + `components/primitives`, `composables/`, `layouts/`, `pages/`, `router/`, `stores/`, `types/`, `utils/`, `assets/styles.css`.
- `api/axios.ts`: baseURL `VITE_API_URL`, interceptor Authorization Bearer, 401 → logout.
- Auth store menyimpan token di localStorage; route guard `requiresAuth`.

### 5.2 CSS & Design Tokens (dari Lunacy)
- **Satu file CSS global** (`src/assets/styles.css`), tanpa Tailwind.
- Token warna: primary red 50–900 (`--primary-red-500: #EB4600`, 600 `#D43A00`, 700 `#B32E00`, dll.), neutral light & dark 50–900, success/danger/warning/info 100–900.
- Token semantik: `--background`, `--surface`, `--text-color`, `--text-dimmed`, `--border-color`, `--font-family-main: "Inter"`.
- Typography responsif: h1 45→65px, h2 35→55, h3 25→45, h4 18→35, h5 16→26, body 14→16.
- Radius: `--border-radius`, `--border-radius-1`, `--border-radius-2`.
- Shadow merah: `--shadow-red-soft: 8px 12px 16px 8px rgba(102, 25, 0, 0.17)` (hasil konversi shadow Lunacy).
- Ikon memakai Iconify (prefix `mdi:` / `tabler:`).

### 5.3 Strategi Tema
- Hanya dua tema: **light / dark** (tanpa state `system`).
- Store Pinia (`theme.store.ts`):
  - Saat pertama kali: baca `localStorage('theme')`; bila kosong cek `prefers-color-scheme: dark`, default light.
  - Toggle mengubah `theme` dan menambah/melepas class **`dark` pada `<html>`**, simpan ke localStorage.
  - CSS default = light di `:root`; override di `html.dark` / `.dark`.
- Keputusan akhir: strategi **root class `.dark` + CSS variables** (bukan `data-theme`, bukan `prefers-color-scheme` sebagai pengatur runtime setelah load).
- Di implementasi repo saat ini `initTheme()` dipanggil saat store dibuat (variasi dari usulan "tanpa initTheme"; perilaku sama).

---

## 6. Design System Component

Filosofi: **Design Tokens → Primitive → Composite → Feature**, variant-system (bukan if-else), komposisi slot, style terpisah dari logic.

### Primitif
`Box`, `Text`, `Icon`, `ButtonBase`, `InputBase`, `InputAffix`, `Divider`.
- `Box`: layout primitive (padding/margin/radius/flex/gap).
- `Text`: tipografi token (`as`, size, weight, color).
- `Icon`: wrapper Iconify dengan ukuran dari props/CSS.
- `ButtonBase` / `InputBase`: tanpa opini label/error.

### Button
- Variant: `primary | outline | ghost | neutral`.
- Size: `sm | md | lg` (diskusi juga `xs`).
- Slot-based (bukan prop `text`), leading/trailing icon opsional.
- Ukuran icon mengikuti size button lewat CSS variable per size (`--btn-font-size`, `--btn-icon-size`), tanpa prop tambahan; icon-only otomatis memakai `:has()`.
- Active state sebagai prop `active` + style `:active` (inset shadow), focus-visible outline, disabled token.
- Di repo: `components/Button.vue`.

### Input Field
- Controlled input (`modelValue` + `update:modelValue`), validasi di parent ala React Controller.
- Props: `type`, `label`, `placeholder`, `required`, `readonly`, `disabled`, `error`, `errorMessage`, `leadingIcon` + slot trailing untuk aksi custom (toggle password, clear, tombol).
- Focus border 2px terlihat seperti 1px tanpa shifting (border 2px transparan/outline/inset strategy; final memakai border + box-shadow ring).
- Style readonly/disabled/error/dark mode.
- Di repo: `components/InputField.vue`.

### Table
- Slot-driven, tidak hardcode kolom/data: `Table`/`TableRoot`, `TableHead`, `TableBody`, `TableRow`, `TableCell`, `TableHeaderCell`, `TableEmpty`.
- Row selectable (`selectable`, `selected`), hover, pressed, transisi ease, `var(--border-radius)`, dark/light.
- Di repo: `components/tables/*`.

### Layout Dashboard
- `DashboardLayout`/`Dashboard.vue` + `DashboardSidebar`, `DashboardHeader`, `DashboardContent`.
- Header: global search di kiri, profil (nama + plan + avatar) di kanan.
- Sidebar fixed di kiri, di atas header (z-index sidebar > header), logo atas, menu scroll, profil + theme toggle di bawah.
- Sticky/fixed: layout `height: 100vh; overflow: hidden`, main `margin-left` mengikuti lebar sidebar, content scrollable.
- Responsive via `useSidebar` + VueUse breakpoints (Tailwind breakpoints):
  - Desktop: expanded 260px / collapsed 80px.
  - 768–1024px otomatis collapse.
  - Mobile (<768px): sidebar tersembunyi (translateX) + backdrop, dibuka lewat tombol toggle.
  - State collapse dipersist ke localStorage.
- `SidebarToggle.vue`: props `position: left|right`, `floating`, dapat dipakai desktop & mobile.
- `SidebarItem.vue`: satu komponen untuk render dari `sidebar.menu.ts` (`label`, `icon`, `to`, `disabled`, children), auto active via route, icon-only otomatis saat collapsed, gaya mirip ghost button.
- `sidebar.menu.ts` di `types/`: single source of truth menu; router memakai nested route layout dashboard + meta `requiresAuth`; guard auth; `scrollBehavior` top.

### Profile & Theme Toggle
- `ProfileMenu.vue`: reusable di header (normal) dan sidebar (prop `reverse`), avatar + nama + plan, klik membuka dropdown menu via slot, click-outside pakai VueUse, dark/light.
- `ButtonTheme.vue`: tombol toggle sederhana 36x36 dengan ikon sun/moon, stateless terhadap store.

### Auth Pages
- `AuthLayout.vue` (centered card max-width ~420px, dark/light) dipakai Login & Register.
- `LoginPage.vue`, `RegisterPage.vue`: memakai InputField + Button yang sudah ada, divider "or", tombol **Google login** (`GoogleButton.vue`), link silang login/register. Backend Google OAuth belum diimplementasikan.

### Metric / Stat Card
- `MetricCard.vue`: props `label`, `value`, `change`, `changeType: 'percent' | 'number'`, `icon`, `trend: 'up'|'down'|'neutral'`, `loading`.
- Trend auto dari `change` jika tidak di-set; ikon `mdi:arrow-up/down/minus`; format perubahan `+`/`−` + (opsional `%`); label "vs last period".
- Hover translate/scale + shadow soft red; animasi fade-slide-up bertingkat saat muncul; skeleton hanya untuk value & change; dark/light.

### Charts
- Library **ECharts** via `vue-echarts`; registrasi modular di `plugins/echarts.ts` (BarChart, LineChart, Grid, Tooltip, Legend, **CanvasRenderer**).
- Tanpa BaseChart wrapper; setiap chart menyusun option sendiri.
- `composables/useECharts.ts`: helper `useEChartsTheme()` membaca CSS variable & status dark untuk warna teks, grid, tooltip, axis pointer, dot hover.
- `SkeletonChart.vue`: skeleton dengan tinggi mengikuti chart.
- `BarChart.vue`: batang dengan radius `--border-radius-1`, tooltip saat hover x-axis/axis pointer shadow, tema light/dark, axis label/grid theme-aware.
- `LineChart.vue`: smooth line, gradient area ke transparan, `symbol: none` + titik muncul saat hover (border kontras), tooltip/background/text theme-aware.
- Props chart (turn 67+): `loading`, `height`, `labels`, `data`, serta konfigurasi **accent color, legends, y-axis name, tick scale**.
- `ChartCard.vue`: card generic berslot chart, props `title`, `icon`, `accentColor` (CSS var `--chart-accent`), slot action, hover border berwarna accent + shadow + translateY, min-height body 240px, dark/light.
- Fix masalah umum: chart height 0 karena parent tanpa tinggi → set height eksplisit; renderer error → registrasi `CanvasRenderer`; `min-width: 0` pada main/content agar chart grid tidak terpotong.

### Routing & Halaman
- Struktur: `router/index.ts` + `routes/public.routes.ts`, `routes/auth.routes.ts`, `routes/dashboard.routes.ts`; layout `PublicLayout`, `AuthLayout`, `DashboardLayout`.
- Dashboard routes nested (`/dashboard`, `analytics`, `reports`, `settings` dst.) dengan lazy import dan `meta.requiresAuth`/`meta.title`.
- Halaman: Landing/Home publik, Login, Register, Dashboard Home, Analytics, Reports, Settings, 404.
- Di repo saat ini baru ada: `HomePage`, `LoginPage`, `RegisterPage`, `NotFoundPage`, `DashboardPage`.

---

## 7. Status Repo Saat Ini vs Brainstorm

### Sudah ada (fondasi)
- Backend: solution + Aspire AppHost/ServiceDefaults, WebAPI .NET 10 dengan Aspire Npgsql + Redis distributed cache, HybridCache, TimescaleDB package, API versioning URL segment, Scalar/OpenAPI.
- Entities `User`, `UserRole`, `ShortUrl`, `ShortUrlChange`, `ShortUrlClick`; `AppDbContext` dengan relasi, global query filter soft delete, filtered index `DeletedAt`, tabel Identity tanpa prefix `AspNet`; `SoftDeleteInterceptor`; migrasi lengkap + `FixSoftDeleteIndexes`.
- Config loader + JWT/Identity config; endpoint auth (`register`, `login`, `logout`, `me`), endpoint shorten dan redirect.
- Frontend: setup Vue/TS/Vite/Pinia/Vue Router/Vitest, `styles.css`, theme store, axios client, public/main routes, Home/Login/Register/404/Dashboard pages.
- Komponen: primitives (`Box`, `Text`, `Divider`), `Button`, `InputField`, `ButtonTheme`, `ProfileMenu`, `SidebarToggle`, `SidebarItem`, layout dashboard, `MetricCard`, `ChartCard`, charts (`BarChart`, `LineChart`, `SkeletonChart`), `useECharts`, `useSidebar`, `plugins/echarts`, tables, `GoogleButton`, home components.

### Belum ada / masih open
- Logika level pengguna (Free/Premium) & kuota 20/50 URL aktif, custom slug, edit max 10x/bulan, batas waktu edit.
- Mekanisme iklan kunjungan pertama + countdown 15 menit + cookie/Redis per visitor; redirect 302 vs 301 per level.
- Endpoint analytics/agregasi + polling dashboard, `?since=`, heatmap geo fields, Timescale hypertable setup/migrasi.
- Background job retensi 90 hari + hard delete cascade.
- URL security (Safe Browsing/URLHaus, rate limiter, CSP, audit log), normalisasi URL.
- Refresh token, email confirmation, Google OAuth backend.
- OpenTelemetry instrumentation.
- Halaman Analytics/Reports/Settings/daftar URL management, integrasi API nyata di frontend, proteksi route guard di router.
- Menyelaraskan `theme.store.ts` dengan keputusan "tanpa initTheme" (opsional; perilaku sudah setara).
- `PublishAot` masih false (target AOT belum diaktifkan).
