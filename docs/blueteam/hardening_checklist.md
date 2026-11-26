# Hardening Checklist — Target Node (Sistem MUSH)

**Target:** `192.168.15.2` (`target-kel15` / `target-mush`)

**OS:** Debian 13

**Gateway Router:** MikroTik CHR (`192.168.15.1` / `10.10.15.1`)

**Standar Minimal:** Minimal 8 kontrol, dengan minimal 2 kontrol di setiap kategori A, B, dan C. Setiap kontrol dilengkapi bukti sebelum dan sesudah konfigurasi.

Seluruh bukti tersimpan di folder [`evidence/`](evidence/). File dengan awalan `before` berisi kondisi awal, sedangkan file dengan awalan `after` berisi hasil setelah hardening. Klik tautan pada kolom Bukti untuk membuka file aslinya.

## Ringkasan Status

| Kategori | Selesai | Sebagian | Belum | Total | 
| ----- | ----- | ----- | ----- | ----- | 
| **A. Access & Authentication** | 5 | 0 | 0 | 5 | 
| **B. Service & Attack Surface** | 4 | 0 | 0 | 4 | 
| **C. Data & Application** | 4 | 0 | 0 | 4 | 
| **Total** | **13** | **0** | **0** | **13** | 

## A. Access & Authentication

| Kontrol | Target Konfigurasi / Parameter | Status | Bukti | 
| ----- | ----- | ----- | ----- | 
| **A.1** Menonaktifkan SSH Root Login | Set `PermitRootLogin no` pada konfigurasi SSH | Selesai | Before konfigurasi: [before menonaktifkan ssh root login.png](evidence/before%20menonaktifkan%20ssh%20root%20login.png) · After konfigurasi: [after menonaktifkan ssh root login.png](evidence/after%20menonaktifkan%20ssh%20root%20login.png) | 
| **A.2** Membuat SSH Key based auth | Set `PubkeyAuthentication yes` | Selesai | Before konfigurasi: [before ssh key-based auth.png](evidence/before%20ssh%20key-based%20auth.png) · After konfigurasi: [after ssh key-based auth.png](evidence/after%20ssh%20key-based%20auth.png) | 
| **A.3** Menonaktifkan Password Auth | Set `PasswordAuthentication no` | Selesai | Before konfigurasi: [before password auth disbale.png](evidence/before%20password%20auth%20disbale.png) · After konfigurasi: [after ssh password auth disable.png](evidence/after%20ssh%20password%20auth%20disable.png) | 
| **A.4** Membatasi Percobaan Login SSH | Set `MaxAuthTries 3` | Selesai | Before konfigurasi: [before membantasi percobaan login ssh.png](evidence/before%20membantasi%20percobaan%20login%20ssh.png) · After konfigurasi: [after membatasi percobaan login ssh.png](evidence/after%20membatasi%20percobaan%20login%20ssh.png) | 
| **A.5** Mengaktifkan Fail2ban | Fail2ban aktif untuk SSH dan login web; IP dengan percobaan gagal berulang diblokir | Selesai | Before: [before konfigurasi fail2ban.png](evidence/before%20konfigurasi%20fail2ban.png) · [before fail2ban.png](evidence/before%20fail2ban.png) · [before fail2ban - brute force login aplikasi.png](evidence/before%20fail2ban%20-%20brute%20force%20login%20aplikasi.png) · After: [after fail2ban login website.png](evidence/after%20fail2ban%20login%20website.png) | 

## B. Service & Attack Surface

| Kontrol | Target Konfigurasi / Parameter | Status | Bukti | 
| ----- | ----- | ----- | ----- | 
| **B.1** Mengaktifkan Firewall (UFW) Default Deny | Kebijakan default `default deny incoming`, `default allow outgoing` | Selesai | Before konfigurasi: [before ufw aktif.png](evidence/before%20ufw%20aktif.png) · After konfigurasi: [after ufw aktif.png](evidence/after%20ufw%20aktif.png) · Status: [after membatasi open port.png](evidence/after%20membatasi%20open%20port.png) | 
| **B.2** Membatasi Port Akses Layanan Utama | Port 80/443 terbuka untuk publik; Port 22 hanya dari subnet manajemen `192.168.56.0/24` dan subnet target `192.168.15.0/29`; Port 5432 hanya dari subnet target `192.168.15.0/29`; Port 53 (DNS) hanya untuk resolusi lokal; aturan `1883/tcp` (MQTT) tidak lagi digunakan dan perlu dihapus dari baseline | Selesai | Before konfigurasi: [before ufw aktif.png](evidence/before%20ufw%20aktif.png) · After konfigurasi: [after membatasi open port.png](evidence/after%20membatasi%20open%20port.png) · Uji akses dari Attacker: [before-ufw-enable.png](evidence/before-ufw-enable.png) · [after ufw enable.png](evidence/after%20ufw%20enable.png) | 
| **B.3** Pembaruan Sistem Operasi & Paket Debian 13 | Memastikan update dan upgrade paket sistem dilakukan serta pembersihan paket tidak terpakai | Selesai | Before konfigurasi: [before update & upgrade sistem.png](evidence/before%20update%20%26%20upgrade%20sistem.png) · After konfigurasi: [after update & upgrade sistem.png](evidence/after%20update%20%26%20upgrade%20sistem.png) | 
| **B.4** Centralized log monitoring | Mengonfigurasi syslog-ng untuk mengirimkan log audit dari Target Node ke Security Onion | Selesai | Before: [before syslog monitoring.png](evidence/before%20syslog%20monitoring.png) · [before monitoring log di security onion.png](evidence/before%20monitoring%20log%20di%20security%20onion.png) · After: [after syslog monitoring.png](evidence/after%20syslog%20monitoring.png) | 

> **Catatan perubahan arsitektur:** Layanan MQTT (port `1883`) tidak lagi digunakan. Screenshot UFW pada baris B.2 masih memuat aturan `1883/tcp` dari baseline; aturan tersebut perlu dihapus. DNS 53 tidak memiliki aturan allow eksplisit sehingga tertutup oleh default deny; jika DNS lokal dibutuhkan, batasi ke localhost/subnet internal.

## C. Data & Application

| Kontrol | Target Konfigurasi / Parameter | Status | Bukti | 
| ----- | ----- | ----- | ----- | 
| **C.1** Membatasi Hak Akses (*Permission*) File Konfigurasi | Set permission `640` pada file `.env` yang menyimpan kredensial aplikasi | Selesai | Before konfigurasi: [before .env dibatasi hak aksesnya.png](evidence/before%20.env%20dibatasi%20hak%20aksesnya.png) · After konfigurasi: [after .env dibatasi hak aksesnya.png](evidence/after%20.env%20dibatasi%20hak%20aksesnya.png) | 
| **C.2** Menghapus Default User & Password PostgreSQL | Menghapus role default `postgres` dan kredensial `postgres/postgres`; aplikasi memakai user khusus `mush` | Selesai | Before: [before hapus user dan password default postgres.png](evidence/before%20hapus%20user%20dan%20password%20default%20postgres.png) · After: [after hapus user postgres.png](evidence/after%20hapus%20user%20postgres.png) · [after menghapus default user postgres dan membuat user khusus aplikasi.png](evidence/after%20menghapus%20default%20user%20postgres%20dan%20membuat%20user%20khusus%20aplikasi.png) | 
| **C.3** Rate Limiting pada Akses Website | Membatasi request rate: `api_login` 10 req/menit, `api_general` 5 req/detik, `api_ingest` 3 req/detik, `page` 5 req/detik, dan `limit_conn` 5 koneksi per IP | Selesai | Before: [before rate limiting akses login.png](evidence/before%20rate%20limiting%20akses%20login.png) · After: [after rate limiting login salah berkali kali.png](evidence/after%20rate%20limiting%20login%20salah%20berkali%20kali.png) · Konfigurasi: [penerapan rate limit untuk mencegah dos pada webserver.png](evidence/penerapan%20rate%20limit%20untuk%20mencegah%20dos%20pada%20webserver.png) | 
| **C.4** Enkripsi Transport HTTPS/TLS dan Domain | HTTPS aktif dengan sertifikat TLS untuk `mush.home.arpa`; HTTP diarahkan ke HTTPS | Selesai | Before konfigurasi: [before konfigurasi ssl.png](evidence/before%20konfigurasi%20ssl.png) · After konfigurasi: [after konfigurasi ssl dan domain.png](evidence/after%20konfigurasi%20ssl%20dan%20domain.png) | 
