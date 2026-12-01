# Product Requirements Document (PRD) — v5.0
## Industrial HSE Training & Competency Management System
### Ruang Lingkup: Migas (Oil & Gas) · Smelter · Mining (Pertambangan) · Konstruksi

| Metadata | Detail |
| :--- | :--- |
| **Modul** | Training & Competency Management (`http://k3.localhost/modules/training/`) |
| **Trial Web Interaktif** | [`http://k3.localhost/modules/training/trial.html`](http://k3.localhost/modules/training/trial.html) |
| **Aplikasi** | TERAS360 — Dashboard K3 (`C:\laragon\www\teras360\dashboard-k3\modules\training\`) |
| **Tema & Design System** | Unified TERAS360 Enterprise Workspace (Selaras dengan Risk Register, Hazard, Permit to Work & Environment — Light & Dark Mode) |
| **Standar Acuan** | ISO 45001:2018 (Kl. 7.2 Competence), PP No. 50/2012 (SMK3), Kepmen ESDM 1827 K/30/MEM/2018 (SMKP Minerba), Permenaker K3 Konstruksi/TKPK/K3 Ruang Terbatas/PAA, CSMS SKK Migas & Klien Smelter/Mining |
| **Tanggal** | 2 Desember 2026 |

---

## 1. Visi Produk & Konteks Industri

Pada proyek **Migas, Smelter, Pertambangan (Mining), dan Konstruksi Berat** (seperti *Refractory & Smelter Maintenance Amman Mineral*, *Freeport Manyar*, *Pertamina RDMP Balikpapan*, dan *Inalum*), data training **bukan sekadar arsip tabel pasif**. Data kompetensi dan sertifikasi adalah **kontrol keselamatan kritis (*Critical Administrative Control*)** yang menentukan:
- Apakah seorang pekerja **boleh masuk ke area site** (*Site Access / Mine Permit / SIMPER / KIMPER*).
- Apakah seorang pekerja **boleh bekerja pada pekerjaan berisiko tinggi** (*Working at Height, Confined Space, Hot Work, Lifting, LOTO/Isolation, Electrical*).
- Apakah perusahaan **lolos audit klien & regulator** (*CSMS, SMKP Minerba, SMK3, Disnaker/Kemnaker, Migas*).

Revamp ini mengubah modul Training Management dari halaman hub lama yang terpecah-pecah (dan memiliki bug SQL/RBAC/FK/N+1) menjadi **Sistem Manajemen Kompetensi & Pelatihan K3 Terintegrasi** yang langsung terhubung dengan operasional lapangan di TERAS360.

---

## 2. Bagaimana Data Training Dipakai & Difungsikan Sebagaimana Mestinya (Operational Data Lifecycle)

Agar data training benar-benar **hidup dan berdampak operasional** (bukan sekadar diinput lalu dilupakan), seluruh data pada modul ini difungsikan ke **6 jalur operasional utama**:

```mermaid
flowchart TD
    HRIS["HRIS (karyawan_baru)<br/>843+ Karyawan Aktif & Proyek"] -->|Auto-Sync Karyawan & Jabatan| TRN["TRAINING & COMPETENCY HUB<br/>Matrix · Records · Evidence · TNA"]
    LMS["E-Learning LMS<br/>(terasmyi_e_learning)"] -->|Auto-Sync Kelulusan Online| TRN

    TRN -->|"1. Competency Gate (Validasi Wajib)"| PTW["Permit to Work (PTW) & CoW<br/>Blokir/Warning jika sertifikat WAH/CSE/LOTO/SIO Expired"]
    TRN -->|"2. Site Readiness & QR Passport"| PASS["Digital Competency Pass (QR)<br/>Scan lapangan oleh HSE/Client: Validasi SIMPER, Induction & Lisensi"]
    TRN -->|"3. Proactive Renewal Radar"| ACT["My Open Actions & Notifikasi WA/Email<br/>Auto-Alert H-60, H-30, H-7 & Expired ke HSE, SPV & Pekerja"]
    TRN -->|"4. Gap-Driven Planning"| TNA["Training Needs Analysis (TNA) & Jadwal<br/>Gap Matrix otomatis jadi daftar peserta & rencana kelas PJK3/Internal"]
    TRN -->|"5. Leading Indicator & Audit"| KPI["Dashboard K3 KPI & Audit CSMS<br/>Training Man-Hours, % Compliance per Site, Paket Evidence PDF/Excel"]
```

### Rincian Fungsi Operasional Data:
1. **Competency Gate di Permit to Work (PTW):**
   - Ketika Supervisor/HSE membuat **Permit to Work** (misal *Working at Height*, *Confined Space*, *Hot Work*, *Lifting/Crane*, *Isolation/LOTO*), sistem memeriksa data `employee_trainings` pelaksana & pengawas.
   - Jika sertifikat/lisensi wajib **Expired** atau **Belum Dimiliki**, sistem menampilkan status **BLOCKED / WARNING** pada PTW sehingga pekerjaan berisiko tinggi tidak bisa dieksekusi oleh personel yang tidak kompeten.
2. **Workforce Site Readiness & Digital Competency Passport (QR Code):**
   - Setiap karyawan memiliki status kesiapan mobilisasi: **`READY TO WORK`**, **`CONDITIONAL (Expiring ≤ 30d)`**, atau **`HOLD / NOT CLEARED`**.
   - Dilengkapi **Digital Competency Card (QR Code)** yang dapat di-scan di *gate* smelter/mining/migas oleh HSE atau Client Representative untuk memverifikasi keaslian Induksi, SIMPER/KIMPER, SIO Kemnaker/BNSP, dan masa berlakunya secara *real-time*.
3. **Proactive Renewal Radar → My Open Actions & WA/Email:**
   - Sertifikat & lisensi (SIO, AK3U, TKPK, First Aider, SIMPER, Induction Tahunan) dipantau otomatis dengan 4 zona:
     - **Valid** (> 60 hari)
     - **Plan Renewal** (31–60 hari) — masuk daftar perencanaan TNA
     - **Critical Expiring** (≤ 30 hari) — otomatis masuk **My Open Actions** HSE & Supervisor + notifikasi pengingat
     - **Expired** (< hari ini) — status merah, otomatis menandai karyawan perlu *re-certification*
4. **Gap-Driven TNA (Training Needs Analysis) & Penjadwalan Kelas:**
   - Sistem membandingkan `Competency Matrix` (kebutuhan jabatan) vs `employee_trainings` (yang sudah dimiliki & masih valid).
   - Selisihnya otomatis membentuk **Daftar Gap TNA** (misal: *"14 Bricklayer belum memiliki Working at Height"*, *"6 Operator SIMPER expired bulan depan"*). Dari gap tersebut, HSE cukup klik **Buat Jadwal Pelatihan** → peserta otomatis terisi → setelah kelas selesai, klik **Complete & Terbitkan Record (Bulk)** tanpa input ulang satu per satu.
5. **Evidence & Audit Readiness (CSMS Migas / SMKP / SMK3 / Client):**
   - Setiap record training mendukung unggah bukti digital (**Scan Sertifikat PDF/JPG**, Nomor Sertifikat, Nomor Lisensi/SIO, Lembaga Penerbit: *Internal TTP / Client Amman-Freeport-Pertamina / PJK3 Kemnaker / BNSP / Migas Cepu*).
   - Export 1 klik ke **Official Excel (.xls)** dengan kop resmi PT. Teras Teknik Perdana + logo ISO, **CSV**, dan **Save to PDF Landscape** siap serah terima audit klien.
6. **Leading Indicator KPI Dashboard K3:**
   - Total **Training Man-Hours** (durasi jam pelatihan × jumlah peserta) dan **% Training Compliance per Proyek** langsung tersedia sebagai metrik *Leading Indicator* di Dashboard K3.

---

## 3. Audit Teknis Bug yang Harus Diperbaiki (Existing Codebase)

| # | Bug Kritis | Lokasi | Solusi |
| :-: | :--- | :--- | :--- |
| **1** | **Fatal SQL Injection `$proyek_filter`** | `tambah.php:54,83,90`, `matrix.php:100`, `manage_trainings.php:37`, `api/save_record.php:43`, `api/save_training.php:41` | Hapus `$proyek_filter` dari query `trainings`, `training_matrix`, `employee_trainings` (tidak punya kolom `id_proyek`). Filter proyek hanya diterapkan pada `terasmyi_hris.karyawan_baru`. |
| **2** | **Typo Role RBAC** | `index.php`, `compliance.php`, `matrix.php`, `manage_trainings.php`, `tambah.php`, `edit.php` | Perbaiki `'HSE Coorporate Manager'` → `'HSE Corporate Manager'` dan sentralisasi fungsi `trainingPermissions($role)`. |
| **3** | **FK Constraint & 799 Karyawan Unsynced** | `sync_employees.php:81,85`, `api/save_record.php:57`, `edit.php:57` | Perbaiki kolom `nama_lengkap`/`id_karyawan` di `sync_employees.php`, tambahkan prefix `'TTP-'` di `api/save_record.php`, dan tambahkan auto-sync `ensureEmployeeExists()` saat menyimpan/membuka detail karyawan HRIS. |
| **4** | **N+1 Query (843+ Query per Load)** | `compliance.php` & `TrainingCompliance.class.php` | Ganti loop query per karyawan menjadi **2 batched query** (`SELECT karyawan` + `SELECT employee_trainings WHERE employee_id IN (...)`). |
| **5** | **Duplikasi Class & Tema Tidak Seragam** | `compliance.php` (78 KB), `index.php`, `_extra_css.php` | Jadikan `TrainingCompliance.class.php` satu-satunya engine; seragamkan seluruh UI dengan tema TERAS360 Dashboard K3 (Light & Dark Mode). |

---

## 4. Arsitektur UI/UX — 6-Tab Unified Enterprise Workspace

Seluruh modul disatukan dalam `/modules/training/` dengan gaya visual yang identik dengan **Risk Register**, **Hazard**, dan **Environment** (`.cow-tabs`, `.cow-kpi-grid`, `.hz-card`, tombol primary `#0f172a`, wrench menu `⚙`, full Dark Mode support):

### 4.1. KPI Strip (6 Kartu Interaktif)
1. **Active Workforce** (Total pekerja aktif per scope proyek + status sinkron HRIS)
2. **Overall Compliance** (`%` kepatuhan rata-rata terhadap Competency Matrix)
3. **Site-Ready Personnel** (Jumlah & `%` pekerja berstatus `READY TO WORK`)
4. **Expiring Soon (≤ 30d)** (Sertifikat & Lisensi SIO/SIMPER yang segera habis)
5. **Expired / Hold** (Sertifikat kedaluwarsa yang memblokir PTW / akses)
6. **Training Man-Hours (YTD)** (Total jam pelatihan untuk Leading Indicator KPI)

### 4.2. Enam Tab Utama Workspace
| Tab | Nama | Fungsi Utama |
| :-: | :--- | :--- |
| **1** | **Compliance & Readiness** | Tabel kepatuhan per karyawan (Nama, Proyek/Sektor, Jabatan, Progress Bar `X/Y`, Gap Wajib, Status Mobilisasi `READY / CONDITIONAL / HOLD`, tombol **Digital Pass QR** & **Edit**). |
| **2** | **Records & Expiry Radar** | Daftar seluruh sertifikat & lisensi (`Valid`, `Plan 60d`, `Expiring 30d`, `Expired`), preview scan bukti sertifikat, tombol **+ Add / Bulk Record**, filter kategori & lembaga penerbit (PJK3/BNSP/Client/Internal). |
| **3** | **TNA & Training Schedule** | Otomatis menampilkan **Gap TNA** dari Matrix (program apa yang paling banyak kurang + daftar kandidat peserta) & **Jadwal Kelas Training** (Planned / Ongoing / Completed) dengan tombol *Complete & Bulk Issue Certificates*. |
| **4** | **Competency Matrix** | Matriks interaktif Jabatan × Program Training (sticky header & column), dikelompokkan berdasarkan klasifikasi industri: *Mandatory Induction*, *High-Risk Safety*, *Statutory / PJK3 / BNSP*, *Equipment / SIMPER / SIO*, *OJT*. |
| **5** | **PTW Competency Gate** | Simulator & verifikator kelayakan tim kerja: pilih jenis pekerjaan berisiko tinggi (*Working at Height, Confined Space, Hot Work, Lifting, LOTO, Electrical*) + pilih pekerja → sistem langsung memvalidasi **PASS / HOLD** beserta syarat sertifikat yang kurang. |
| **6** | **Master Catalog** | CRUD jenis training, kode, kategori, sektor relevan (`Migas`, `Smelter`, `Mining`, `Konstruksi`), masa berlaku (bulan), durasi jam (`duration_hours`), wajib lisensi (`requires_license` + `license_type`), dan penerbit standar. |

---

## 5. Ekstensi Skema Database (Backward-Compatible / Idempotent)

Tetap mempertahankan 100% data existing (`employees` 44+ rows, `trainings` 21 rows, `training_matrix` 147 rows, `employee_trainings` 755 rows) dengan penambahan kolom & tabel secara idempotent (`ADD COLUMN IF NOT EXISTS` / `CREATE TABLE IF NOT EXISTS`):

1. **Tabel `trainings` (penambahan kolom opsional):**
   - `industry_sector VARCHAR(100) DEFAULT 'All'` (`Migas, Smelter, Mining, Konstruksi` atau `All`)
   - `provider_type VARCHAR(60) DEFAULT 'Internal'` (`Internal`, `Client`, `PJK3 / Kemnaker`, `BNSP`, `Migas Cepu`)
   - `duration_hours DECIMAL(5,1) DEFAULT 4.0` (untuk kalkulasi Training Man-Hours)
   - `ptw_work_type VARCHAR(80) NULL` (mapping otomatis ke tipe PTW: `WAH`, `CSE`, `HW`, `LIFT`, `LOTO`, `ELEC`)
2. **Tabel `employee_trainings` (penambahan kolom opsional):**
   - `provider_name VARCHAR(150) NULL` (Lembaga penerbit / Trainer)
   - `evidence_file VARCHAR(255) NULL` (Path upload scan sertifikat PDF/JPG)
   - `duration_hours DECIMAL(5,1) NULL` (Jam pelatihan aktual)
   - `verification_status ENUM('Verified','Pending','Rejected') DEFAULT 'Verified'`
3. **Tabel Baru `training_schedules` & `training_schedule_participants`:**
   - Menyimpan rencana/jadwal kelas dari hasil TNA (Judul, Jenis Training, Proyek, Tanggal, Trainer/Vendor PJK3, Lokasi, Kuota, Status `Planned / Ongoing / Completed`) dan daftar peserta hadir yang bisa dikonversi 1-klik menjadi `employee_trainings`.

---

## 6. Trial Web Interaktif (Live Prototype)

Untuk memudahkan review alur kerja, tampilan, dan pemanfaatan data secara langsung sebelum implementasi ke database produksi, telah disiapkan **Trial Web Interaktif** di:

- **URL Lokal:** [`http://k3.localhost/modules/training/trial.html`](http://k3.localhost/modules/training/trial.html)
- **File:** `C:\laragon\www\teras360\dashboard-k3\modules\training\trial.html`

Fitur yang sudah bisa langsung dicoba di Trial Web:
- Tema **TERAS360 Dashboard K3** lengkap dengan tombol **Dark Mode / Light Mode**.
- Filter **Sektor & Site Proyek** (*Smelter Amman Mineral*, *Freeport Manyar*, *Pertamina RDMP Balikpapan*, *Inalum Batu Bara*).
- Seluruh **6 Tab Interaktif** (Compliance & Readiness, Records & Expiry Radar, TNA & Schedule, Competency Matrix, PTW Competency Gate Simulator, Master Catalog).
- **Modal Digital Competency Passport (QR Card)** yang bisa diklik dari tiap karyawan.
- **Modal Bulk Record Training** (input banyak karyawan sekaligus + auto-hitung expiry).
- **PTW Competency Gate Live Check** (simulasi validasi pekerja sebelum izin kerja diterbitkan).

---

## 7. Tahapan Implementasi Setelah Persetujuan

1. **Fase 1 (Core & Bugfix):** Refactor `TrainingCompliance.class.php` (anti N+1, auto-sync HRIS, fix `$proyek_filter` & RBAC, auto-migration kolom baru).
2. **Fase 2 (Unified UI Workspace):** Implementasi `index.php` 6-tab + `edit.php` + `export_pdf.php` (Landscape) + update `includes/sidebar.php`.
3. **Fase 3 (Operational Integration):** Koneksi ke **PTW Competency Gate** (`modules/permit/`), **My Open Actions** (`modules/kpi/my_actions.php` untuk expiry ≤ 30 hari), dan **KPI Leading Indicator** (`Training Man-Hours`).
4. **Fase 4 (Verification):** Uji sintaks `php -l`, uji query DB untuk Superadmin & user proyek, uji bulk save & upload evidence, serta uji export Excel/CSV/PDF.
