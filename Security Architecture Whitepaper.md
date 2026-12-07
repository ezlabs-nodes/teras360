# Security Architecture Whitepaper & Level 1 Security Baseline Report

**Platform:** HSE Management System - Integrated Management System (IMS)  
**Standard Alignment:** OWASP Top 10 / OWASP ASVS Level 1-2, ISO/IEC 27001 Readiness, UU PDP No. 27/2022 Readiness  
**Status:** Security-Hardened & VAPT / Audit-Ready

---

## 1. Ringkasan Eksekutif Keamanan

Platform **HSE Management System (IMS)** dirancang dengan prinsip *Security by Design* dan *Least Privilege* untuk melindungi data sensitif keselamatan kerja (HSSE), sumber daya manusia (HRIS), dan dokumen terkendali (ISO 45001).

Sistem ini **siap menjalani uji penetrasi independen (VAPT)** oleh tim IT Security klien sebelum maupun setelah *Go-Live*.

---

## 2. 8 Kontrol Pertahanan Keamanan (*Defense-in-Depth*) yang Aktif

| No | Domain Keamanan | Kontrol Teknis yang Diterapkan | Status |
| :--- | :--- | :--- | :--- |
| **1** | **Identity & Enterprise SSO** | OAuth 2.0 + PKCE (`S256`) untuk Google Workspace & Microsoft Entra ID (M365), validasi `state` (`hash_equals`), dan mode ketat `registered_only = true` (mencegah registrasi liar). | **Aktif** |
| **2** | **Brute-Force & Account Protection** | Rate Limiting otomatis **maksimal 5x gagal login / 15 menit** (`HTTP 429`) berbasis IP & akun + pesan error generik (*anti-account enumeration*). | **Aktif** |
| **3** | **Password & Session Hardening** | Hashing `bcrypt` (`password_verify`), token sesi ter-hash `SHA-256` di database, *Single-Session Enforcement*, `session_regenerate_id(true)`, cookie `HttpOnly + Secure + SameSite`, tanpa raw token di URL produksi. | **Aktif** |
| **4** | **SQL Injection & CSRF Defense** | Prepared Statements (`mysqli::prepare`) pada jalur autentikasi & query inti + token CSRF (`random_bytes(24)` + `hash_equals`) pada form login & aksi kritis. | **Aktif** |
| **5** | **Browser & Transport Defense** | `X-Frame-Options: DENY` / `SAMEORIGIN`, `CSP: frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `X-Powered-By` disembunyikan, dan **HSTS (`max-age=31536000; includeSubDomains; preload`)** otomatis aktif di HTTPS. | **Aktif** |
| **6** | **Secret & File Isolation** | Kredensial DB & OAuth dipisahkan di `.env` (di luar *Document Root* web di server produksi) + proteksi `.htaccess` (`403 Forbidden` untuk `.env`, `.sql`, `.log`, `database/`, `config/brand.php`, `Options -Indexes`). | **Aktif** |
| **7** | **Multi-Tenant Data Isolation** | Arsitektur **Database-per-Tenant** dengan *Dedicated MySQL User* yang hanya memiliki hak akses ke database klien terkait (0% risiko kebocoran lintas perusahaan). | **Aktif** |
| **8** | **Audit Trail & Recovery** | Pencatatan lengkap `sso_audit_logs` (IP, User-Agent, Provider, Timestamp), dukungan Cloudflare WAF/DDoS, dan kebijakan *Automated Daily Backup* (retensi 30 hari). | **Aktif** |

---

## 3. Panduan Verifikasi Independen Level 1 (Gratis - Rp 0)

Setelah sistem online di domain HTTPS produksi (misal `https://summit.zeroharm.tech` atau domain klien), Anda dapat langsung mencetak **2 laporan pihak ketiga gratis** ini untuk dilampirkan di proposal penawaran:

### A. Cara Mendapatkan **Qualys SSL Labs Grade A+** (2 Menit)
1. Pastikan domain Anda aktif menggunakan **HTTPS** (via cPanel **AutoSSL / Let's Encrypt** atau **Cloudflare Full Strict**).
2. Pastikan TLS 1.2 & TLS 1.3 aktif (matikan TLS 1.0/1.1 di cPanel/Cloudflare).
3. Header **HSTS** (`Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`) **sudah otomatis terpasang** di `.htaccess` kami — inilah syarat utama yang menaikkan nilai dari **Grade A -> Grade A+**.
4. Buka https://www.ssllabs.com/ssltest/ -> masukkan domain Anda (`summit.<domain-anda>`) -> klik **Submit** -> tunggu ~60 detik -> screenshot hasil **Overall Rating: A+**!
5. Cek juga skor header keamanan gratis di https://securityheaders.com/ -> masukkan URL yang sama -> simpan hasil Grade **A / A+**.

### B. Cara Menjalankan Scan **OWASP ZAP** & Export Laporan PDF/HTML (10 Menit)
1. Download & install **OWASP ZAP** (gratis, open-source standar industri global): https://www.zaproxy.org/download/
2. Buka OWASP ZAP -> pilih **Automated Scan**:
   - **URL to attack:** masukkan `http://summit.zeroharm.localhost/login.php` (untuk scan lokal) atau `https://summit.<domain-anda>/login.php` (untuk scan staging/produksi).
   - Klik **Attack** -> tunggu hingga Spider & Active Scan selesai 100%.
3. Klik menu atas **Report -> Generate Report...** -> pilih template **Modern HTML Report** -> klik **Generate Report** -> simpan sebagai PDF (`Print -> Save as PDF`).
4. Lampirkan laporan **OWASP ZAP** + screenshot **SSL Labs A+** + dokumen **Security Architecture Whitepaper** ini di proposal Anda sebagai bukti **Level 1 Security Baseline**!
