# PRD & Technical Playbook: Instalasi Google SSO, Microsoft Entra ID SSO & Migrasi Domain Masa Depan

**Dokumen:** Technical Playbook & Standard Operating Procedure (SOP)  
**Berlaku untuk:** `HSE Management System` (Commercial White-Label / `zeroharm`) & `TERAS360`  
**Status:** Production-Verified & Ready to Archive

> [!NOTE]
> Dokumen ini dirancang sebagai panduan permanen yang bisa Anda simpan dan pakai ulang kapan saja, termasuk ketika domain **`zeroharm.tech`** habis di bulan Februari dan Anda ingin memindahkan sistem ke domain baru atau domain milik klien pembeli tanpa membangun ulang dari awal.

---

## 1. Arsitektur Autentikasi & Kontrol Keamanan (Sudah Terpasang)

Sistem menggunakan pola **Single-Door SSO (`SUMMIT`)** dengan 3 metode login yang terintegrasi ke satu database pusat (`sso_users`):

```mermaid
flowchart LR
    U["User Browser / Mobile"] --> L["SUMMIT Login<br/>(Day/Night UI + Rate Limit + Security Headers)"]
    L -->|Email + Password| S["ZeroHarmSSO / TerasSSO<br/>(bcrypt + CSRF + Single Session)"]
    L -->|Tombol Google| G["Google OAuth 2.0 + PKCE (S256)<br/>/auth/google/login.php -> callback.php"]
    L -->|Tombol Outlook/M365| M["Microsoft Entra ID + PKCE (S256)<br/>/auth/microsoft/login.php -> callback.php"]
    G --> V{"Cek sso_users<br/>(registered_only = true)"}
    M --> V
    V -->|Terdaftar & Aktif| OK["Buat HttpOnly Cookie<br/>Masuk ke Ecosystem / K3 / HRIS / SUMMIT"]
    V -->|Tidak Terdaftar| DENY["Tolak & Catat di sso_audit_logs"]
```

### 5 Lapisan Keamanan yang Sudah Aktif di Kedua Sistem
1. **Brute-Force Rate Limiting:** Maksimal **5x gagal login dalam 15 menit** (per IP atau akun) -> otomatis diblokir (`HTTP 429`) selama 15 menit.
2. **Proteksi `.env`, `.sql`, `.log` via `.htaccess`:** Akses langsung dari browser diblokir (`403 Forbidden`) + `Options -Indexes`.
3. **Production Cookie-Only Handoff:** Di domain produksi, cookie `HttpOnly + Secure` berlaku lintas subdomain sehingga tidak ada token mentah di query URL (`?sso_ticket=`).
4. **Anti Account Enumeration:** Pesan error login dibuat seragam (*"Invalid email/username or password"*) agar penyerang tidak bisa memindai email aktif.
5. **HTTP Security Headers:** `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.

---

## 2. Tutorial Instalasi Google / Gmail SSO (100% Gratis Selamanya)

Google Sign-In dengan scope dasar (`openid email profile`) **100% gratis selamanya**, tidak membutuhkan kartu kredit, tidak perlu mengaktifkan Billing, dan tidak memerlukan verifikasi berbayar Google.

### Langkah 1: Buat Project di Google Cloud Console
1. Buka https://console.cloud.google.com dan login dengan akun `@gmail.com` biasa.
2. Lewati tawaran *Free Trial / Billing* jika muncul.
3. Klik dropdown project di kiri atas -> **New Project** -> isi nama (contoh: `Enterprise SSO`) -> **Create**.

### Langkah 2: Konfigurasi OAuth Consent Screen & Audience
1. Buka menu kiri **APIs & Services -> OAuth consent screen** (atau **Google Auth Platform -> Audience**).
2. Pilih **External**, isi App Name & Support Email, lalu **Save**.
3. **Untuk Testing Cepat (maks. 100 email):** Scroll ke bagian **Test users** -> **+ Add users** -> masukkan alamat Gmail penguji -> **Save**.
4. **Untuk Produksi Tanpa Batas User:** Buka menu **Branding** -> isi *Application home page* (`https://<domain-anda>`), *Privacy policy link* (`https://<domain-anda>`), dan *Authorized domains* (`<domain-anda>`) -> **Save** -> kembali ke **Audience** -> klik **Publish app**.

### Langkah 3: Buat OAuth Client ID (Web Application)
1. Buka **Google Auth Platform -> Clients -> + Create client** (Application type: **Web application**).
2. Pada bagian **Authorized redirect URIs**, masukkan URL callback:
   - **Lokal (Laragon):** wajib pakai `http://localhost/...` (Google **menolak** subdomain `.localhost`):
     ```text
     http://localhost/<folder_project>/dashboard-k3/auth/google/callback.php
     ```
   - **Produksi (HTTPS):**
     ```text
     https://k3.<domain-anda>/auth/google/callback.php
     ```
3. Klik **Create**, lalu **Download JSON** atau salin **Client ID** dan **Client Secret** (`GOCSPX-...`).

### Langkah 4: Pasang Kredensial & Daftarkan Gmail User
1. Tempel di file `.env` (berada di luar docroot subdomain di cPanel):
   ```env
   GOOGLE_CLIENT_ID=ISI_CLIENT_ID_ANDA.apps.googleusercontent.com
   GOOGLE_CLIENT_SECRET=GOCSPX-ISI_CLIENT_SECRET_ANDA
   # Kosongkan GOOGLE_REDIRECT_URI di produksi agar otomatis mendeteksi https://k3.<domain-anda>/auth/google/callback.php
   GOOGLE_REDIRECT_URI=
   ```
2. Daftarkan alamat Gmail karyawan/user di database SSO (`sso_users.gmail_email`):
   ```sql
   UPDATE sso_users SET gmail_email = 'nama@gmail.com' WHERE username = 'admin';
   ```

### Troubleshooting Cepat Google SSO
- **`Error 400: redirect_uri_mismatch`**: URL callback yang dikirim PHP tidak sama persis dengan daftar *Authorized redirect URIs* di Google Cloud (cek klik *detail error*, samakan persis huruf kecil & `http`/`https`).
- **`HTTP 401: Google token exchange failed`**: Ada karakter salah pada `GOOGLE_CLIENT_SECRET` (sering tertukar huruf `I` besar vs `l` kecil - selalu copy-paste dari file JSON).
- **Masa Berlaku:** `Client ID` & `Client Secret` Google **berlaku selamanya** selama project tidak dihapus.

---

## 3. Tutorial Instalasi Microsoft / Outlook / M365 SSO (100% Gratis)

Microsoft Entra ID App Registration juga **100% gratis** tanpa langganan Azure berbayar.

### Langkah 1: Register Application di Azure Portal
1. Buka https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade dan login dengan akun Microsoft (`@outlook.com`, `@hotmail.com`, atau akun M365 perusahaan).
2. Klik **`+ New registration`**:
   - **Name:** `Enterprise SSO` (atau nama produk/klien).
   - **Supported account types:** Pilih opsi ke-3:
     **`Any Entra ID Tenant + Personal Microsoft accounts`**
     *(Agar mendukung login M365 lintas perusahaan sekaligus Outlook pribadi).*
   - **Redirect URI:** Pilih platform **`Web`**, isi `https://k3.<domain-anda>/auth/microsoft/callback.php`.
3. Klik **Register**.

### Langkah 2: Tambahkan Semua Redirect URI
1. Di halaman **Overview** app yang baru dibuat, klik link **`1 web, 0 spa, 0 public client`** (atau menu kiri **Manage -> Authentication**).
2. Klik **+ Add URI** dan tambahkan seluruh URI lokal + produksi:
   ```text
   http://localhost/<folder_project>/dashboard-k3/auth/microsoft/callback.php
   https://k3.<domain-anda>/auth/microsoft/callback.php
   ```
3. Klik **Save**.

### Langkah 3: Ambil Client ID & Buat Client Secret
1. Dari menu **Overview**, salin **Application (client) ID** (format UUID).
2. Masuk menu kiri **Manage -> Certificates & secrets** -> klik **`+ New client secret`**.
3. Pilih **Expires: 24 months** (maksimum) -> klik **Add**.
4. **PENTING:** Salin teks dari kolom **`Value`** (segera simpan karena akan tersembunyi setelah halaman di-refresh). **Jangan** salin *Secret ID*.

### Langkah 4: Pasang Kredensial & Daftarkan Email Microsoft User
1. Tempel ke file `.env`:
   ```env
   MS_TENANT_ID=common
   MS_CLIENT_ID=ISI_APPLICATION_CLIENT_ID_UUID
   MS_CLIENT_SECRET=ISI_CLIENT_SECRET_VALUE
   MS_REDIRECT_URI=
   ```
2. Daftarkan alamat Outlook/M365 user di database SSO (`sso_users.outlook_email`):
   ```sql
   UPDATE sso_users SET outlook_email = 'nama@perusahaan.com' WHERE username = 'admin';
   ```

> [!WARNING]
> **Pengingat Rotasi 2 Tahun (Microsoft):** Berbeda dengan Google yang berlaku selamanya, *Client Secret* Microsoft memiliki masa berlaku maksimal **24 bulan (2 tahun)**. Sebelum jatuh tempo, cukup buat secret baru di menu *Certificates & secrets* lalu ganti nilai `MS_CLIENT_SECRET` di `.env`.

---

## 4. Playbook Migrasi Domain (Jika `zeroharm.tech` Tidak Diperpanjang di Bulan Februari)

Karena seluruh sistem sudah dirancang **White-Label & Modular**, Anda **TIDAK perlu membangun ulang atau cloning ulang** saat `zeroharm.tech` habis di bulan Februari atau saat berpindah ke domain baru (misalnya `hse-enterprise.com` atau domain milik pembeli).

Cukup lakukan **5 langkah ini (~10 menit)** untuk memindahkan seluruh ekosistem ke `<domain-baru>`:

### Checklist Migrasi ke `<domain-baru>`

| Langkah | Lokasi / File | Perubahan yang Dilakukan |
| :--- | :--- | :--- |
| **1. Folder & Subdomain cPanel** | `/home/terasmyi/<domain-baru>/` | Pindahkan (atau rename) folder `/home/terasmyi/zeroharm.tech/` menjadi `/home/terasmyi/<domain-baru>/`. Arahkan subdomain (`sso.`, `summit.`, `ecosystem.`, `k3.`, `hris.`, `doc.`, `csms.`, `elearning.`, `itdesk.`, `audit.`, `logistic.`, `material.`, `project.`) ke subfolder masing-masing, lalu jalankan **AutoSSL**. |
| **2. Update `.env` Pusat** | `/home/terasmyi/<domain-baru>/.env` | Ganti `APP_DOMAIN=<domain-baru>`, `APP_NAME="..."`, dan `APP_VENDOR="<domain-baru>"`. Pastikan `GOOGLE_REDIRECT_URI=` dan `MS_REDIRECT_URI=` tetap kosong agar auto-detect ke `https://k3.<domain-baru>/...`. |
| **3. Update Domain di SSO Core & DB** | `sso/ZeroHarmSSO.php` & tabel `sso_modules` | 1. Di `ZeroHarmSSO.php` (`cookieDomain()` & `getModuleBaseUrl()`), ganti `'zeroharm.tech'` -> `'<domain-baru>'`.<br>2. Jalankan 1 query SQL di database SSO:<br>`UPDATE sso_modules SET base_url_prod = REPLACE(base_url_prod, 'zeroharm.tech', '<domain-baru>');` |
| **4. Update Redirect URI OAuth (Tanpa Buat App Baru)** | Google Cloud Console & Azure Portal | Anda **tetap bisa memakai Client ID & Secret yang sama**! Cukup tambahkan 2 URL baru:<br>- Google: `https://k3.<domain-baru>/auth/google/callback.php`<br>- Microsoft: `https://k3.<domain-baru>/auth/microsoft/callback.php`<br>*(Hapus URI lama `zeroharm.tech` setelah migrasi selesai).* |
| **5. Update Flutter Mobile (Jika Dipakai)** | `zeroharm-mobile/lib/` | Ganti base URL API dari `https://k3.zeroharm.tech` -> `https://k3.<domain-baru>`, lalu jalankan `flutter build apk --release`. |

### Rekomendasi Penting Sebelum `zeroharm.tech` Habis (Februari)
1. **Simpan backup lokal lengkap:** Paket [zeroharm_cpanel_ready.zip](file:///C:/laragon/www/zeroharm/_deploy_package/zeroharm_cpanel_ready.zip) (`62.72 MB`) + `database/cpanel_sql/*.sql` + file JSON Google OAuth Anda sudah tersimpan aman di PC lokal dan bisa dipakai di domain apa pun di masa depan.
2. **Jangan gunakan email `@zeroharm.tech` sebagai email pemulihan akun Google Cloud / Azure:** Pastikan akun Google Cloud (`techzeroharm@gmail.com` / Gmail pribadi) dan akun Azure Anda memakai email yang tetap aktif meski domain `zeroharm.tech` tidak diperpanjang.
3. **Jika menjual lisensi ke klien:** Sebelum serah terima ke klien, selalu **rotasi `SSO_SECRET_KEY`** di `.env`, buat OAuth Client terpisah milik klien (atau rotasi `GOOGLE_CLIENT_SECRET` & `MS_CLIENT_SECRET`), dan aktifkan kembali `otp_channel = 'email'` atau Google 2FA pada akun `superadmin`.
