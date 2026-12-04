# Product Requirements Document (PRD): TERAS360 HSE Mobile App (Flutter — iOS & Android)

> **Produk:** TERAS360 HSE Management System — Native Mobile App (**iOS & Android**)  
> **Perusahaan:** PT. Teras Teknik Perdana  
> **Sumber UI Prototype:** `C:\laragon\mobile-app\index.html` (15 Layar Mobile Lengkap `P01`–`P15` + `css/theme.css` + `js/app.js`)  
> **Backend Terhubung:** Ekosistem TERAS360 (`C:\laragon\www\teras360` — `dashboard-k3`, `sso`, `summit`, `hris`, `it_desk`)  
> **Tech Stack Target:** **Flutter 3.44.4 (Dart 3.12 — sudah terpasang di mesin lokal)** + **PHP 8.3 REST API Gateway (`/api/mobile/v1/`, cPanel Shared Hosting Ready)**  
> **Status:** Draft PRD v1.0 (Menunggu Review & Konfirmasi User)

---

## 1. Ringkasan Eksekutif & Tujuan Produk

### 1.1 Latar Belakang
Prototype interaktif 15 layar di `C:\laragon\mobile-app\index.html` sudah memvalidasi alur visual dan UX mobile TERAS360 HSE secara bersih (*Nexadash-inspired Clean Monochrome + Cobalt Blue*). Agar dapat dipakai secara nyata oleh pekerja lapangan, Safetyman, HSE Supervisor, dan Site Manager di area proyek (seperti **AMMAN Mineral Smelter**, Gresik, Cilegon, hingga Head Office), aplikasi ini akan dibangun menjadi **aplikasi mobile native berbasis Flutter** yang:

1. **Satu Codebase untuk iOS & Android:** Performa native 60/120 fps, akses kamera & QR Scanner instan, biometrik (FaceID / Sidik Jari), dan notifikasi push.
2. **Terhubung Langsung ke Data Live TERAS360:** Seluruh data (Hazard, 30 Pre-Use Inspection, Periodic Inspection, PTW/ATW, Incident, KPI/Leading Indicator, Training CR80/LOTO, dan IT Help Desk) tersinkronisasi *real-time* dengan database MySQL `k3.teras360.my.id` dan HRIS `terasmyi_hris.karyawan_baru`.
3. **Offline-First untuk Area Proyek Sinyal Lemah:** Pekerja tetap dapat mengisi *Hazard Report* dan *Pre-Use Inspection* beserta foto di area smelter/tambang tanpa sinyal; aplikasi otomatis menyimpannya secara lokal dan mengunggah begitu koneksi kembali tersedia.
4. **Zero Perubahan Infrastruktur Server:** Menggunakan **PHP 8.3 REST API Gateway** ringan di dalam `dashboard-k3/api/mobile/v1/` sehingga 100% kompatibel dengan cPanel Shared Hosting existing tanpa perlu menyewa server Node.js/VPS tambahan.

---

## 2. Arsitektur Sistem End-to-End

```mermaid
flowchart LR
    subgraph Mobile["Flutter Mobile App (iOS & Android)"]
        UI["15 Screens P01–P15\n(Theme 1:1 theme.css)"]
        State["Riverpod + GoRouter"]
        Offline["Offline Draft & Sync Queue\n(Hive / SQLite)"]
        Native["Camera, QR Scanner,\nBiometric, FCM/APNs"]
        UI --> State
        State --> Offline
        State --> Native
    end

    subgraph API["TERAS360 Mobile API Gateway (PHP 8.3 cPanel)"]
        Auth["Auth & SSO Bridge\n(JWT + Refresh Token\n+ Email/WA OTP + 2FA)"]
        Ops["HSE Operational API\n(Hazard, Pre-Use, Insp,\nPTW, Incident, PDF)"]
        Wallet["Workforce & Support API\n(HRIS, CR80/LOTO,\nIT Desk Tickets)"]
    end

    subgraph DB["Existing TERAS360 Databases (MySQL)"]
        K3DB[("dashboard-k3 DB\n(Hazards, Inspections,\nPTW, KPI, Training)")]
        HRISDB[("terasmyi_hris\n(karyawan_baru)")]
        ITDB[("it_desk & sso\n(Users, OTP, Tickets)")]
    end

    State -- "HTTPS JSON + Bearer JWT" --> Auth
    State -- "HTTPS JSON + Multipart Photo" --> Ops
    State -- "HTTPS JSON" --> Wallet
    Auth --> ITDB
    Auth --> HRISDB
    Ops --> K3DB
    Wallet --> HRISDB
    Wallet --> K3DB
    Wallet --> ITDB
```

---

## 3. Pemetaan 1:1 — 15 Layar Prototype ↔ Flutter Route ↔ API TERAS360

Seluruh 15 layar pada `C:\laragon\mobile-app\js\app.js` dipetakan langsung ke modul backend `C:\laragon\www\teras360`:

| Screen | Nama Layar (`mobile-app`) | Flutter Route | Endpoint API (`/api/mobile/v1/...`) | Sumber Data TERAS360 |
| :---: | :--- | :--- | :--- | :--- |
| **P01** | Get Started / Welcome | `/welcome` | *(Lokal / Auto-cek JWT)* | — |
| **P02** | Onboarding Carousel (3 Slides) | `/onboarding` | *(Lokal / SharedPrefs)* | — |
| **P03** | Login SUMMIT SSO | `/login` | `POST /auth/login`, `POST /auth/oauth` | `sso/TerasSSO.php`, `users` |
| **P04** | Register / Ajukan Akses | `/register` | `POST /auth/register-request` | `it_desk` (Account Request) |
| **P05** | OTP & Google 2FA Verification | `/otp` | `POST /auth/verify-otp`, `POST /auth/resend-otp` | `sso` (Email/WA OTP & 2FA) |
| **P06** | HSE Executive Dashboard | `/home` | `GET /dashboard/summary` | `_kpi_live_engine.php`, `_lagging_live_engine.php` |
| **P07** | Quick Publish & QR Hub | `/publish` *(Sheet)* | *(Native QR Scanner → Deep Link ke P09/P10/P14)* | `mobile_scanner` |
| **P08** | Hazard Hub & Top-3 Energy | `/hazards` | `GET /hazards?period=...` | `hazard_report`, `hazards` |
| **P09** | Report New Hazard (4-Step) | `/hazards/new` | `POST /hazards` *(Multipart + Offline Queue)* | `hazard_report`, `hazard_attachments` |
| **P10** | Pre-Use (30 Alat) & Periodic | `/inspections` | `GET/POST /preuse`, `GET/POST /inspections` | `preuse_general_inspections`, `kpi_inspections` |
| **P11** | Control of Work (PTW) | `/permits` | `GET/POST /permits` | `permit_transmittals` |
| **P12** | Incident & Event Log | `/incidents` | `GET/POST /incidents` | `insiden` (`event-notification`) |
| **P13** | Analytics & Monthly PDF | `/analytics` | `GET /analytics`, `GET /reports/monthly-pdf` | `_monthly_report_engine.php` |
| **P14** | Workforce & Digital License | `/wallet` | `GET /training/wallet`, `GET /training/workforce` | `TrainingCompliance.class.php` *(Badge ID only)* |
| **P15** | Profile, Settings & IT Desk | `/profile` | `GET/PUT /profile`, `GET/POST /itdesk/tickets` | `users`, `karyawan_baru`, `it_desk` |

---

## 4. Spesifikasi Teknis Flutter & Design System Parity

### 4.1 1:1 Theme Mapping (`css/theme.css` → `lib/core/theme/app_theme.dart`)
- **Colors:** Canvas `#F6F7F9`, Surface `#FFFFFF`, Hairline `#ECEEF2`, Obsidian `#1C1F23`, Ink `#14171A`, Ink Muted `#5B636E`, Primary Cobalt `#1565C0`, Secondary Cobalt `#2B85E4`, Success `#15803D/#E9FBF0`, Warning `#B45309/#FEF3C7`, Danger `#D32525/#FDECEC`.
- **Typography:** `Instrument Sans` (Body & UI), `Alata` (Display), `Source Code Pro` (Badge ID, ATW, OTP) dengan `FontFeature.tabularFigures()` pada seluruh angka KPI.
- **Custom Signature Widgets:**
  - `CobaltDualLineChart` (`fl_chart` + custom vertical highlight band & dark `#1C1F23` tooltip).
  - `SteppedHatchedBarChart` (`CustomPainter` 45° diagonal hatch pada Top-3 bar).
  - `MonochromeShiftHeatmap` (Grid shift × hari dengan floating pill badge).
  - `FlipCr80LicenseCard` (Animasi flip 3D depan/belakang + `qr_flutter` Live Audit QR).
  - `NexaBottomNav` (4 tab + tombol bulat `#1C1F23` melayang di tengah).

### 4.2 Paket Flutter Utama (`pubspec.yaml`)
- **Arsitektur & Routing:** `flutter_riverpod`, `go_router`
- **Networking & Auth:** `dio`, `flutter_secure_storage`, `local_auth` (FaceID / Sidik Jari)
- **Offline Storage:** `hive_flutter`, `connectivity_plus`
- **Hardware & Field Ops:** `mobile_scanner` (QR/Barcode), `image_picker`, `flutter_image_compress` (kompres foto lapangan < 600 KB), `qr_flutter`
- **Visual & Docs:** `google_fonts`, `lucide_icons`, `fl_chart`, `url_launcher`, `share_plus`
- **Notifikasi:** `firebase_core`, `firebase_messaging` (FCM Android + APNs iOS)

---

## 5. Desain Backend Mobile API Gateway & Keamanan

### 5.1 Autentikasi Stateless JWT + SUMMIT SSO Bridge
Karena aplikasi native mobile tidak memakai PHP session cookie browser secara persisten, kita menambahkan lapisan **REST API Gateway** di `dashboard-k3/api/mobile/v1/`:
1. User login via `POST /auth/login` (Email/Username + Password, atau OAuth token Google/M365).
2. Jika OTP/2FA aktif, server mengirim kode ke Email/WA melalui engine SUMMIT SSO existing dan mengembalikan `otp_challenge_token`.
3. Setelah `POST /auth/verify-otp` valid, server menerbitkan:
   - **Access Token (JWT HS256, masa berlaku 15 menit)** — dikirim di header `Authorization: Bearer <token>`.
   - **Refresh Token (Random 64-byte hash, masa berlaku 30 hari)** — disimpan terenkripsi di iOS Keychain / Android Keystore (`flutter_secure_storage`).
4. Hanya memerlukan **2 tabel ringan baru** di MySQL (100% non-destruktif):
   - `mobile_refresh_tokens` (`id`, `user_id`, `token_hash`, `device_name`, `platform` [`ios`/`android`], `expires_at`, `revoked_at`)
   - `mobile_device_tokens` (`id`, `user_id`, `fcm_token`, `platform`, `app_version`, `updated_at`)

### 5.2 Aturan Keamanan & Privasi Wajib
> [!IMPORTANT]
> **Zero KTP `nik` Exposure:** Seluruh endpoint API mobile **dilarang keras** mengembalikan kolom NIK KTP 16-digit dari `terasmyi_hris.karyawan_baru`. Identitas karyawan hanya menggunakan **Project Badge ID** (contoh: `TTP-30103086`).

- **Multi-Tenant Project Isolation:** Semua query API otomatis menerapkan filter `id_proyek` sesuai role user (`getActiveIndicatorProjectScope`).
- **Offline Queue Safety:** Draft offline (Hazard & Pre-Use) disimpan terenkripsi di perangkat dan ditandai `idempotency_key` (UUID) agar tidak pernah terjadi duplikasi data saat sinkronisasi ulang.

---

## 6. Strategi Build & Distribusi (Android & iOS dari Mesin Windows)

| Platform | Metode Build | Jalur Distribusi | Prasyarat |
| :--- | :--- | :--- | :--- |
| **Android (`.apk` / `.aab`)** | **Langsung di PC Windows ini** (`flutter build apk --release` / `appbundle`) — Flutter 3.44.4 sudah terpasang! | Distribusi langsung APK internal PT. TTP, atau Google Play Store (Internal/Production Track) | Android SDK + Keystore penandatanganan |
| **iOS (`.ipa`)** | **Cloud Mac Build CI/CD** (**Codemagic** atau **GitHub Actions `macos-latest`**) — otomatis kompilasi Xcode & signing tanpa perlu membeli Mac fisik | **Apple TestFlight** (untuk kru & manajemen TTP) atau Apple App Store / Enterprise | Akun Apple Developer Program (\$99/tahun) |

---

## 7. Roadmap Implementasi Bertahap

| Fase | Ruang Lingkup | Hasil Siap Uji |
| :---: | :--- | :--- |
| **Fase 1 — Foundation, Auth & Dashboard** | Buat API Gateway PHP `/api/mobile/v1/` (Auth JWT/OTP + Dashboard + Profile), inisialisasi proyek Flutter (`C:\laragon\teras360_mobile`), implementasi Design System `AppTheme` 1:1 `theme.css`, serta layar **`P01`–`P06` & `P15`**. | Login asli ke akun SUMMIT SSO TERAS360, verifikasi OTP, & lihat data live Dashboard K3 di HP Android/Emulator. |
| **Fase 2 — Field Operations, QR & Offline** | API + Flutter layar **`P07`–`P10`** (Quick Publish, Native QR Scanner, Hazard Hub & 4-Step Wizard + Kamera, 30 Pre-Use Forms + Dual QR, Periodic Team Inspection) + **Offline Draft & Auto-Sync Queue**. | Pekerja lapangan sudah bisa lapor Hazard & isi Pre-Use Inspection via HP (online maupun offline). |
| **Fase 3 — PTW, Incident, Analytics & Wallet** | API + Flutter layar **`P11`–`P14`** (Control of Work PTW + Shift Heatmap, Incident/Event Notification, Analytics + Buka/Share Monthly Report PDF, Interactive Flip CR80 License ID Card & Personal LOTO Tag). | 100% seluruh 15 layar prototype aktif terhubung ke TERAS360. |
| **Fase 4 — Push Notif, Biometric & Release** | Integrasi FCM/APNs (notif Hazard baru/overdue & PTW approval), Biometric Login, Dark Mode, Multi-bahasa (`ID/EN/中文`), Build Release Android APK/AAB & konfigurasi CI/CD iOS TestFlight. | Siap rilis resmi ke seluruh karyawan PT. Teras Teknik Perdana (iOS & Android). |

---

## 8. Keputusan Terbuka (Mohon Konfirmasi Sebelum Mulai Implementasi)

Sebelum saya mulai membuat folder proyek Flutter dan API Gateway PHP-nya, mohon konfirmasi 3 hal singkat:

1. **Lokasi Proyek Flutter:** Apakah proyek Flutter diletakkan di `C:\laragon\www\teras360-mobile` *(rekomendasi, sejajar dengan workspace `c:\laragon\www`)* atau di dalam `C:\laragon\mobile-app\flutter_app`?
2. **URL Backend Uji Coba:** Untuk pengembangan tahap awal, apakah Flutter langsung diarahkan ke server production **`https://k3.teras360.my.id`** (dengan toggle switch ke lokal `http://10.0.2.2` / IP Laragon untuk testing)?
3. **Target Cakupan Awal:** Apakah kita mulai mengeksekusi **Fase 1 terlebih dahulu** (API Gateway Auth + Dashboard + Scaffold Flutter `P01`–`P06` & `P15` yang sudah bisa langsung di-run dan di-build APK), lalu lanjut bertahap ke Fase 2–4?
