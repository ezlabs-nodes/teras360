# Product Requirements Document (PRD) — v6.0
## Upgrade Training & Competency Management: Project-Based Architecture, CR80 High-Risk License ID Card & Advanced Compliance Analytics

| Metadata | Detail |
| :--- | :--- |
| **Modul Target** | `http://k3.localhost/modules/training/` (`C:\laragon\www\teras360\dashboard-k3\modules\training\`) |
| **Referensi Desain ID Card** | `http://hris.localhost/pages/personalia/index.php` (Modal Cetak ID Card CR80 Depan & Belakang) |
| **Referensi Desain Analytics** | `modules/event-notification/index.php` (*Advanced Event Analytics & Domino Root Cause Insights*) |
| **Status** | Draft untuk Persetujuan User |
| **Tanggal** | 2 Desember 2026 |

---

## 1. Ringkasan Permintaan & Tujuan Upgrade

Upgrade v6.0 ini menyempurnakan 4 pilar strategis agar modul **Training & Competency Management** benar-benar siap operasional di lapangan proyek **Migas, Smelter, Mining, dan Konstruksi**:

1. **Project-Based Isolation (Berbasis Proyek Masing-Masing):**
   - **Master Catalog (`trainings`)**, **Competency Matrix (`training_matrix`)**, dan **TNA & Schedule (`training_schedules`)** kini **terpisah per proyek (`id_proyek`)** — karena setiap klien/proyek (misal *Amman Mineral Smelter*, *Freeport Manyar*, *Pertamina RDMP Balikpapan*, *Inalum Batu Bara*) memiliki regulasi induksi, SIMPER, dan matriks kompetensi yang berbeda.
2. **Competency License ID Card CR80 (Sisi Depan & Belakang Siap Cetak):**
   - Bukan sekadar QR/Barcode biasa, melainkan **Kartu ID & Lisensi Kerja Berisiko Tinggi (CR80 — 85.6mm × 54mm)** yang mengacu pada standar desain ID Card di HRIS Personalia:
     - **Sisi Depan (Front — High-Risk Job License):** Foto pekerja dari HRIS + Identitas + daftar **High-Risk Job Authorization** di samping foto (misal: *Working at Height — EXPIRED / VALID*, *CSE — EXPIRED / VALID*, *Hot Work*, *Lifting/SIO*, *LOTO*, *SIMPER*).
     - **Sisi Belakang (Back — Training Record & Verification QR/Barcode):** Daftar seluruh training yang sudah diikuti pekerja + **QR Code & Barcode verifikasi** yang langsung terhubung ke halaman verifikasi lapangan & `?tab=records`.
3. **Peningkatan Tab Records (`?tab=records`) & Verifikasi Scan QR/Barcode:**
   - Saat QR/Barcode di kartu di-scan di lapangan (ketika ada temuan/pertanyaan audit *"Pekerja ini sudah training WAH/CSE belum?"*), halaman langsung menampilkan **Profil Verifikasi Pekerja + Status High-Risk Job + Riwayat Training & Bukti Sertifikat** secara instan (baik via `?tab=records&emp={id}` maupun halaman verifikasi cepat).
4. **Advanced Compliance & Readiness Analytics (Interaktif, Responsif, Informatif & Komunikatif):**
   - Menyematkan **Advanced Training Analytics Panel** di tab `Compliance & Readiness` yang meniru kualitas visual & interaktivitas **Advanced Event Analytics & Domino Root Cause Insights** (Hero bar gelap, toggle `Charts + Tables` / `Tables Only`, 5 Executive Insight Cards, Live Multi-Filter Bar, 4–5 grafik interaktif **Chart.js 4.4**, **Chart Reading Guide**, serta kotak **Actionable Insight Narrative**).

---

## 2. Arsitektur Project-Based (Master Catalog · Matrix · TNA & Schedule)

### 2.1. Perubahan Skema Database (Idempotent & Aman untuk Data Existing)
Seluruh data eksisting (`trainings` 21 baris, `training_matrix` 147 baris) akan tetap aman dan otomatis terpetakan ke proyek default (`id_proyek = 1` — *Refractory Repair and Maintenance Services / Amman Mineral*, atau `0` untuk *Global Corporate Standard*):

| Tabel | Perubahan Kolom & Index | Perilaku Operasional |
| :--- | :--- | :--- |
| **`trainings`** | Tambah `id_proyek INT NOT NULL DEFAULT 0` (`0` = Global Corporate Standard, `> 0` = Spesifik Proyek). Hapus unique tunggal `training_name` jika perlu, ganti unique `(id_proyek, training_name)`. | Saat proyek dipilih (misal *RDMP Balikpapan*), Master Catalog menampilkan **program khusus proyek tersebut + opsi Global Corporate Standard**. Admin proyek dapat menambah/mengedit program khusus proyeknya tanpa mengganggu proyek lain. |
| **`training_matrix`** | Tambah `id_proyek INT NOT NULL DEFAULT 1`. Index `(id_proyek, position, training_name)`. | **Setiap proyek memiliki Competency Matrix sendiri.** Tersedia tombol **"Copy Matrix dari Proyek Lain"** agar HSE dapat menduplikasi template matrix antar proyek dalam 1 klik. |
| **`training_schedules`** | Sudah memiliki `id_proyek INT`. Wajib terisi sesuai proyek aktif. | **TNA Gap** dihitung khusus dari karyawan + Competency Matrix proyek aktif; jadwal kelas & peserta otomatis terisolasi per proyek. |

### 2.2. Pengalaman Pemilihan Proyek (Project Selector)
- **User Proyek (Site Manager, HSE Supervisor, Safetyman, HSE Officer):** Otomatis terkunci ke `$_SESSION['id_proyek']` sehingga hanya melihat & mengelola Master Catalog, Matrix, TNA, dan Karyawan proyeknya sendiri.
- **Superadmin / HSE Corporate Manager:** Dapat memilih proyek spesifik melalui **Project Selector Bar** di bagian atas workspace (atau memilih `All Projects` pada mode Compliance Overview untuk melihat perbandingan lintas site, sementara saat mengedit Matrix / Master Catalog memilih proyek target).

---

## 3. Desain Kartu ID & Lisensi Kompetensi CR80 (Depan & Belakang)

Mengacu langsung pada modal **Cetak ID Card CR80** di `hris/pages/personalia/index.php` (`85.6mm × 54mm`), namun dirancang khusus untuk **HSE Competency & High-Risk Job License**:

### 3.1. Tata Letak Sisi Depan (Front — High-Risk Job License Card)
Format **CR80 Landscape (`85.6mm × 54mm`)** agar **Foto Pekerja** dan kolom **High-Risk Job** tampil lega, jelas terbaca dari jarak dekat di lapangan, dan profesional:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ [LOGO] PT. TERAS TEKNIK PERDANA · HSE COMPETENCY LICENSE   [READY/HOLD] │
├──────────────────────────┬──────────────────────────────────────────────┤
│                          │  HIGH RISK JOB AUTHORIZATION                 │
│     ┌──────────────┐     │  ● Working at Height (WAH)  [EXPIRED]        │
│     │ FOTO PEKERJA │     │  ● Confined Space (CSE)     [EXPIRED]        │
│     │  (dari HRIS) │     │  ● Hot Work & Fire Watch    [VALID 05/27]    │
│     └──────────────┘     │  ● Lifting / Rigging (SIO)  [VALID 08/27]    │
│  AHMAD FAUZI             │  ● Energy Isolation (LOTO)  [VALID 03/27]    │
│  Refractory Supervisor   │  ● SIMPER / Equipment       [NOT AUTH]       │
│  TTP-30101 · Amman Site  │                                              │
└──────────────────────────┴──────────────────────────────────────────────┘
```

- **Foto Pekerja:** Otomatis mengambil foto profil asli dari HRIS (`terasmyi_hris.karyawan_baru.photo_url` melalui `TerasSSO::resolveHrisPhotoUrl`), dengan fallback avatar inisial jika foto belum diunggah.
- **Status High-Risk Job (Live dari `employee_trainings`):**
  - **Hijau (`VALID`):** Memiliki sertifikat/lisensi aktif (> 30 hari) + bulan/tahun expiry.
  - **Kuning (`EXPIRING`):** Berlaku ≤ 30 hari (perlu renewal segera).
  - **Merah (`EXPIRED`):** Sudah lewat masa berlaku (tidak boleh melakukan pekerjaan tersebut).
  - **Abu-abu (`NOT AUTH` / `N/A`):** Belum memiliki sertifikat/otorisasi pekerjaan tersebut.

### 3.2. Tata Letak Sisi Belakang (Back — Completed Trainings & Field Verification QR/Barcode)
Dirancang agar bisa **langsung dicetak di sisi belakang ID Badge** pekerja:

```
┌─────────────────────────────────────────────────────────────────────────┐
│ RIWAYAT TRAINING & SERTIFIKASI TERCATAT        │  SCAN VERIFIKASI LIVE  │
├────────────────────────────────────────────────┤  ┌──────────────────┐  │
│ ✓ Site Safety Induction      (Exp: 10 Apr 27)  │  │   [ QR CODE ]    │  │
│ ✓ Working at Height (TKPK)   (Exp: 15 Aug 27)  │  │                  │  │
│ ✓ Confined Space Entry       (Exp: 01 Sep 27)  │  └──────────────────┘  │
│ ✓ LOTO & Energy Isolation    (Exp: 20 Mar 27)  │   ||||||||||||||||||   │
│ ✓ Hot Work & Fire Watch      (Exp: 05 May 27)  │      TTP-30101         │
│ ✓ OJT Manual Handling        (Valid)           │                        │
│ (+N lainnya — Scan QR untuk daftar lengkap)    │  Scan jika ada temuan  │
├────────────────────────────────────────────────┴────────────────────────┤
│ Gol. Darah: O  |  MCU: Valid s/d Des 26  |  TERAS360 HSE Verification   │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Print-Ready CR80:** Modal preview menampilkan sisi Depan & Belakang berdampingan + tombol **Cetak ID Badge (CR80)** dengan CSS `@media print` khusus yang hanya mencetak kedua sisi kartu secara presisi (mengaktifkan *Background Graphics*).
- **Fungsi Scan QR / Barcode Verifikasi Lapangan:**
  - QR Code mengarah ke `http://k3.localhost/modules/training/verify_card.php?emp={id_karyawan}` (dan juga tombol **"Lihat di Tab Records"** → `?tab=records&emp={id_karyawan}`).
  - Jika ada pertanyaan atau temuan di lapangan (*"Apakah pekerja ini sudah ikut training Confined Space?"*), HSE/Client/Pengawas cukup scan QR di belakang ID card → langsung tampil status **CLEARED / HOLD**, daftar High-Risk Job, seluruh riwayat sertifikat + nomor SIO/SIMPER + tombol buka scan PDF bukti sertifikat!

---

## 4. Peningkatan Tab Records (`?tab=records`)

Menyempurnakan tampilan `http://k3.localhost/modules/training/?tab=records` agar selaras dengan kartu verifikasi:
1. **Filter Karyawan Cepat (`?tab=records&emp={id}`):**
   - Jika dibuka dengan parameter `emp` (misal dari hasil scan QR atau klik dari Compliance), muncul **Employee Competency Summary Banner** di atas tabel berisi: Foto pekerja, Nama & Jabatan, Proyek, chip status **High-Risk Job**, tombol **Cetak License ID Card (CR80)**, dan tombol **Reset Filter Semua Karyawan**.
2. **Peningkatan Tabel Records:**
   - Menambahkan **Foto/Avatar mini pekerja**, tombol cepat **ID Card CR80** langsung di baris record, badge **High-Risk Tag** (`WAH`, `CSE`, `HW`, `LIFT`, `LOTO`), indikator sisa hari (`Valid 180d` / `Expiring 14d` / `Expired 5d`), dan preview bukti sertifikat PDF/JPG.
   - Tambahan filter cepat **High-Risk Job Only** & **License/SIO Only**.

---

## 5. Advanced Compliance & Readiness Analytics (Referensi: Advanced Event Analytics & Domino Root Cause Insights)

Pada tab **`Compliance & Readiness`**, tampilan diperkaya menjadi **Interactive Executive Intelligence Dashboard** dengan pola desain yang identik dengan `modules/event-notification/index.php`:

### 5.1. Struktur Panel Advanced Analytics
- **Toggle Mode di Toolbar:** Tombol **`Advanced Analytics`** (default **ON** pada tab Compliance, bisa di-collapse jika user hanya ingin fokus pada tabel) + segmented switch **`Charts + Tables`** | **`Tables Only`**.
- **Executive Hero Bar (`.adv-hero-bar`):**
  - Judul: **`Advanced Training Compliance & Workforce Readiness Insights`**
  - Subjudul: *TERAS360 HSE · Competency Intelligence (ISO 45001 · SMKP Minerba · SMK3 · CSMS)*
  - Tombol **`Chart Reading Guide`** (modal panduan membaca grafik untuk manajemen & auditor klien).
- **Actionable Insight Narrative Strip (Komunikatif):**
  - Secara otomatis merangkum temuan kunci dalam bahasa yang jelas & komunikatif sesuai filter aktif, misalnya:
    > **Key Readiness Insight:** Dari **843 pekerja aktif**, **77%** memenuhi standar kompetensi (**651 Ready**, **192 Hold**). Gap terbesar saat ini adalah **Amman SHES Induction (190 pekerja)** dan **Working at Height (42 pekerja)**. Segera jadwalkan batch pelatihan di tab *TNA & Schedule*.
- **Live Interactive Multi-Filter Bar (`.adv-filter-bar`):**
  - Filter simultan tanpa reload: `Site / Proyek`, `Jabatan / Posisi`, `Readiness Status`, `High-Risk Job (WAH/CSE/HW/LIFT/LOTO)` + tombol **Reset Filters** — setiap perubahan langsung memperbarui **KPI Cards, seluruh Grafik Chart.js, Insight Narrative, dan Tabel Karyawan sekaligus!**

### 5.2. Empat Panel Visualisasi Interaktif (Chart.js 4.4.1)
1. **Panel 1 (Full-Width Split — seperti TRIFR/LTIFR Panel):**
   - **Kiri:** *Compliance & Readiness Distribution by Site / Project* (Stacked Bar: `Ready` hijau, `Conditional` kuning, `Hold` merah — klik bar proyek langsung memfilter tabel!).
   - **Kanan:** *High-Risk Job Authorization Breakdown* (Grouped Horizontal Bar untuk `WAH`, `CSE`, `Hot Work`, `Lifting/SIO`, `LOTO`, `SIMPER` menunjukkan jumlah pekerja `Authorized/Valid` vs `Expiring/Expired` vs `Not Authorized`).
2. **Panel 2 (Grid 2 Kolom):**
   - **Kiri:** *Top 10 Competency Gaps / TNA Bottlenecks* (Horizontal Bar Pareto — mengurutkan program training dengan kekurangan peserta terbanyak, dilengkapi mini-table).
   - **Kanan:** *Certificate & License Expiry Forecast (6 Bulan Ke Depan + Expired)* (Bar/Line Chart — memproyeksikan gelombang kadaluarsa sertifikat per bulan agar HSE bisa merencanakan jadwal & anggaran PJK3 lebih awal).
3. **Panel 3 (Compliance by Position / Jabatan):**
   - Ringkasan kepatuhan per jabatan (`Refractory Supervisor`, `Bricklayer Specialist`, `HSE Personnels`, dll.) dengan progress bar interaktif yang bisa diklik untuk langsung memfilter daftar pekerja di bawahnya.

---

## 6. Rencana File yang Akan Diperbarui / Dibuat

| File | Perubahan |
| :--- | :--- |
| **`modules/training/includes/TrainingCompliance.class.php`** | Tambah migrasi `id_proyek` di `trainings` & `training_matrix`, fungsi `cloneProjectMatrix()`, resolver foto HRIS (`photo_url` + `golongan_darah` + `mcu_expired_date`), kalkulator status **High-Risk Job per Karyawan** (`WAH`, `CSE`, `HW`, `LIFT`, `LOTO`, `SIMPER`), dan agregator data untuk 4 chart Advanced Analytics. |
| **`modules/training/index.php`** | (1) Project-scoped Master Catalog, Competency Matrix (+ tombol *Copy Matrix dari Proyek Lain*), dan TNA & Schedule; (2) Sematkan **Advanced Training Compliance & Readiness Insights** (Chart.js 4.4, toggle `Charts+Tables`/`Tables Only`, Chart Reading Guide, Narrative Insights, Live Multi-Filter); (3) Ganti modal QR lama dengan **Modal Pratinjau & Cetak License ID Card CR80 (Depan & Belakang)**; (4) Upgrade `?tab=records` dengan Employee Verification Banner (`?emp=`) + filter High-Risk + tombol ID Card CR80. |
| **`modules/training/verify_card.php`** *(Baru)* | Halaman verifikasi cepat hasil scan QR/Barcode di lapangan (mobile-friendly, tampilkan Foto + Status `CLEARED/HOLD` + High-Risk Job + seluruh sertifikat & link PDF bukti). |
| **`modules/training/api/action.php`** | Dukung `id_proyek` pada `save_matrix`, `add_position`, `delete_position`, `save_master_training`, `clone_matrix` (duplikasi matrix antar proyek). |

---

## 7. Kriteria Penerimaan (Acceptance Criteria)

- [ ] Setiap proyek dapat memiliki **Master Catalog**, **Competency Matrix**, dan **TNA & Schedule** masing-masing secara independen (ditambah fitur *Copy Matrix dari Proyek Lain*).
- [ ] Klik tombol **License ID Card** (dari `Compliance & Readiness` maupun `Records`) menampilkan kartu **CR80 Depan & Belakang** dengan **Foto pekerja HRIS**, daftar **High-Risk Job (Valid/Expiring/Expired/Not Auth)** di samping foto, daftar **Training yang sudah diikuti** di sisi belakang, **QR Code + Barcode**, dan bisa langsung di-**Print** presisi CR80.
- [ ] Scan QR Code membuka halaman verifikasi lapangan (`verify_card.php` / `?tab=records&emp=...`) yang langsung menjawab status training pekerja secara real-time.
- [ ] Tab `Compliance & Readiness` menampilkan **Advanced Training Analytics** (Chart.js 4.4, `Charts + Tables` / `Tables Only`, *Chart Reading Guide*, *Narrative Insights*, dan live cross-filtering) yang responsif di Light & Dark Mode.
