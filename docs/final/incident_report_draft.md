# Incident Report — Simulated SOC Engagement

## Sistem MUSH (Monitoring Fermentasi Berbasis IoT)

**Mata Kuliah:** TEK1314 Keamanan Siber  
**Kelas:** A  
**Kelompok:** 15  
**Target Node:** `192.168.15.2` (`target-kel15` / `target-mush`)  
**Monitoring Node:** `192.168.15.3` (Security Onion)  
**Attacker Node:** `10.10.15.254` (Kali Linux)  
**Gateway:** MikroTik CHR (`192.168.15.1` / `10.10.15.1`)

| Nama | NIM | Peran |
| ----- | ----- | ----- |
| Muhammad Nabeel Ar'Rafi | J0404241028 | Lead |
| Christian Leonardo Setiawan | J0404241084 | Red Team |
| Muhammad Ilham Firdaus | J0404241092 | Blue Team |
| Tia Nurhasanah | J0404241035 | Blue Team |

> **Status: DRAFT — belum final.**  
> Dokumen ini disusun dari artefak Minggu 1–13. Bagian yang belum memiliki bukti eksplisit ditandai `[PERLU BUKTI]` dan tidak boleh dianggap sebagai hasil akhir. Isi bagian tersebut setelah eksekusi dan verifikasi ulang.
>
> **Versi Word:** [`incident_report_draft.docx`](incident_report_draft.docx) — memuat tabel, gambar bukti yang tersedia, dan template bukti yang belum tersedia.

## Peta Kelengkapan Draft

| Bagian Panduan | Status | Catatan |
| ----- | ----- | ----- |
| 1. Ringkasan Eksekutif | Draft | Sudah merangkum temuan yang memiliki bukti |
| 2. Deklarasi Tech Stack & Arsitektur | Siap | Mengacu pada deklarasi Minggu 9 dan IP plan |
| 3. Preparation | Siap | Ringkasan 13 kontrol hardening |
| 4. Detection & Analysis | Sebagian | Recon dan brute force memiliki bukti; SQLi dan DoS belum |
| 5. Containment, Eradication & Recovery | Sebagian | Kontrol mitigasi sudah ada; verifikasi SQLi/DoS belum |
| 6. Verification | Sebagian | Verifikasi recon dan brute force tersedia; SQLi/DoS belum |
| 7. Post-Incident Activity / Lessons Learned | Draft | Berdasarkan temuan dan gap yang terdokumentasi |
| 8. Lampiran | Siap | Tautan artefak dan lampiran bukti pada versi Word |

---

## 1. Ringkasan Eksekutif

Laporan ini merangkum simulasi insiden keamanan pada replika backend sistem **MUSH (Monitoring Fermentasi Berbasis IoT)** yang dijalankan Kelompok 15. Target Node adalah server **Debian 13** `192.168.15.2` yang menyediakan SSH (22), DNS lokal (53), web dashboard Nginx/React (80/443), dan PostgreSQL (5432). Monitoring dilakukan menggunakan **Security Onion** `192.168.15.3`, sedangkan Red Team beroperasi dari **Kali Linux** `10.10.15.254` melalui gateway **MikroTik CHR**.

Rangkaian simulasi mengacu pada tiga skenario di `attack_plan.md`: (1) **reconnaissance** dengan Nmap, (2) **serangan Web/API** dengan SQL injection, dan (3) **uji ketersediaan** dengan SYN flood. Pada draft ini, bukti yang sudah tersedia mencakup hasil reconnaissance, uji **credential brute force** pada endpoint login, dan bukti hardening before/after. Hasil SQL injection dan DoS masih berstatus terencana dan ditandai `[PERLU BUKTI]`.

Temuan utama:

- Baseline Nmap menemukan port **22, 53, 80, dan 443** terbuka pada Target Node; port **5432** tidak terlihat dari zona attacker.
- Halaman login menampilkan kredensial default **`operator` / `operator123`**; uji brute force berhasil memperoleh **HTTP 200** sebelum fail2ban diaktifkan.
- Setelah fail2ban dan rate limiting diterapkan, seluruh percobaan login berulang ditolak dengan **HTTP 401**.
- Gateway MikroTik CHR mengekspos **FTP (21), Telnet (23), Winbox (8291), dan SCCP (2000)**; port **53 dnsmasq** pada target terbuka pada baseline meskipun tidak memiliki aturan allow eksplisit di UFW.
- Hardening baseline **13/13 kontrol** telah selesai; verifikasi ulang dengan Nmap setelah UFW masih perlu didokumentasikan.

**Kesimpulan:** kontrol akses dan autentikasi sudah berfungsi untuk menutup sebagian besar permukaan serangan. Namun, kebocoran kredensial pada halaman login dan layanan manajemen gateway masih menjadi risiko utama yang harus ditutup sebelum replika dianggap aman.

---

## 2. Deklarasi Tech Stack & Arsitektur

### 2.1 Tech Stack

| Komponen | Implementasi (Asli & Replika) | Port / Parameter | Fokus Keamanan |
| ----- | ----- | ----- | ----- |
| **Sistem Operasi** | Debian 13 | Host `192.168.15.2/29` | Server backend & target simulasi |
| **Akses Server** | SSH key-based auth | Port `22` | Akses administrasi; password auth nonaktif |
| **Web Server** | Nginx | Port `80` / `443` | Web server, reverse proxy, API |
| **Dashboard** | React.JS | Disajikan via Nginx | Antarmuka pengguna (frontend) |
| **Database** | PostgreSQL | Port `5432` | Penyimpanan data telemetry & autentikasi |
| **DNS** | dnsmasq | Port `53` | Resolusi nama lokal `mush.home.arpa` |
| **HTTPS/TLS** | Nginx + TLS | Port `443` | Enkripsi transport dashboard dan API |
| **Monitoring** | Security Onion | `192.168.15.3` | IDS/NSM dan syslog collector |

### 2.2 Arsitektur & IP Plan

| Host | IP Address | OS | Peran |
| ----- | ----- | ----- | ----- |
| **Target-Server** | `192.168.15.2` | Debian 13 | Server web, database, DNS |
| **Monitoring Node** | `192.168.15.3` | Security Onion | NIDS/NSM dan syslog collector |
| **Attacker-PC** | `10.10.15.254` | Kali Linux | Node penyerang |
| **Router Gateway** | `192.168.15.1` / `10.10.15.1` | MikroTik CHR | Routing antar-zona |

Zona target menggunakan subnet `192.168.15.0/29`, sedangkan zona attacker menggunakan `10.10.15.0/24`. Topologi dan skema IP lengkap tersedia di [`../design/topology.png`](../design/topology.png) dan [`../design/ip_plan.md`](../design/ip_plan.md).

> **Catatan:** Gambar topologi dan file Packet Tracer merupakan ilustrasi desain. Implementasi gateway pada lab menggunakan **MikroTik CHR**; antarmuka yang dipakai adalah `ether1` (zona target) dan `ether2` (zona attacker).

### 2.3 Attack Surface

Berdasarkan deklarasi tech stack dan hasil reconnaissance:

| Port | Layanan | Eksposur | Catatan |
| ----- | ----- | ----- | ----- |
| `22/tcp` | SSH | Terbatas | Hanya dari subnet manajemen `192.168.56.0/24` dan subnet target `192.168.15.0/29` |
| `53/tcp` | DNS dnsmasq | Lokal/internal | Resolusi nama `mush.home.arpa`; ditemukan terbuka pada baseline, perlu dibatasi ke localhost/subnet internal |
| `80/tcp` | HTTP Nginx | Publik | Diarahkan ke HTTPS |
| `443/tcp` | HTTPS Nginx | Publik | TLS untuk `mush.home.arpa` |
| `5432/tcp` | PostgreSQL | Terbatas | Hanya dari subnet target `192.168.15.0/29` |

> **Catatan perubahan arsitektur:** MQTT (port `1883`) tidak lagi digunakan. Aturan UFW `1883/tcp` pada screenshot baseline masih ada dan perlu dihapus agar tidak menyisakan attack surface yang tidak terpakai.

Gateway MikroTik CHR juga memiliki layanan manajemen yang terlihat dari hasil scan: FTP (21), Telnet (23), Winbox (8291), dan SCCP (2000). Layanan tersebut tidak termasuk dalam daftar port yang diizinkan pada Target Node dan menjadi temuan terpisah pada Bagian 4.1.

---

## 3. Preparation

### 3.1 Hardening Baseline

Sebelum simulasi serangan, Blue Team menerapkan **13 kontrol hardening** pada Target Node. Ringkasan status:

| Kategori | Kontrol | Selesai | Bukti |
| ----- | ----- | ----- | ----- |
| **A. Access & Authentication** | A.1–A.5 | 5/5 | [`../blueteam/hardening_checklist.md`](../blueteam/hardening_checklist.md) |
| **B. Service & Attack Surface** | B.1–B.4 | 4/4 | [`../blueteam/hardening_checklist.md`](../blueteam/hardening_checklist.md) |
| **C. Data & Application** | C.1–C.4 | 4/4 | [`../blueteam/hardening_checklist.md`](../blueteam/hardening_checklist.md) |
| **Total** |  | **13/13** |  |

Kontrol kunci yang relevan untuk laporan insiden:

- **A.1–A.4:** root login SSH dinonaktifkan, autentikasi berbasis key diaktifkan, password authentication dimatikan, dan `MaxAuthTries` dibatasi menjadi 3.
- **A.5:** fail2ban aktif untuk SSH dan login web; percobaan gagal berulang diblokir.
- **B.1–B.2:** UFW aktif dengan kebijakan default deny incoming; hanya port 80/443 yang terbuka publik, sedangkan 22 dan 5432 dibatasi ke subnet tertentu. DNS 53 tidak memiliki aturan allow eksplisit sehingga tertutup oleh default deny; aturan `1883/tcp` (MQTT) masih ada di screenshot baseline dan perlu dihapus karena layanan tidak lagi digunakan.
- **B.3:** paket Debian 13 diperbarui dan di-upgrade.
- **B.4:** syslog-ng mengirimkan log audit Target Node ke Security Onion.
- **C.1:** permission file `.env` dibatasi menjadi `640`.
- **C.2:** role default `postgres` dan kredensial `postgres/postgres` dihapus; aplikasi memakai user khusus `mush`.
- **C.3:** rate limiting Nginx diterapkan pada endpoint login, API umum, ingest, dan halaman. Nilai yang dipakai: `api_login 10r/m`, `api_general 5r/s`, `api_ingest 3r/s`, `page 5r/s`, dan `limit_conn 5`.
- **C.4:** HTTPS/TLS aktif untuk domain `mush.home.arpa`.

> **Catatan residual risk:** bukti [`after menghapus default user postgres dan membuat user khusus aplikasi.png`](../blueteam/evidence/after%20menghapus%20default%20user%20postgres%20dan%20membuat%20user%20khusus%20aplikasi.png) menunjukkan user `mush` masih memiliki atribut **Superuser**. Untuk prinsip least privilege, role aplikasi sebaiknya diturunkan ke hak minimum yang dibutuhkan. Rekomendasi ini dicatat pada Bagian 7.

### 3.2 Baseline Traffic dan Logging

Security Onion menerima log dari Target Node melalui syslog. Bukti [`after syslog monitoring.png`](../blueteam/evidence/after%20syslog%20monitoring.png) menunjukkan log `sshd` dan `systemd-logind` dari `192.168.15.2` sudah masuk ke collector. Sebelum konfigurasi, dashboard Kibana masih kosong ([`before syslog monitoring.png`](../blueteam/evidence/before%20syslog%20monitoring.png)) dan direktori konfigurasi `syslog-ng/conf.d/` belum berisi konfigurasi ([`before monitoring log di security onion.png`](../blueteam/evidence/before%20monitoring%20log%20di%20security%20onion.png)).

---

## 4. Detection & Analysis

**Kronologi singkat:**

| Waktu | Aktivitas | Aktor | Bukti |
| ----- | ----- | ----- | ----- |
| 2026-11-26 16:05 | Pemindaian Nmap pada `192.168.15.2` dan `192.168.15.0/29` | Red Team | [`Reconnaissance...png`](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) |
| November 2026 | Uji credential brute force pada endpoint login | Red Team | [`bruteforce.png`](../redteam/evidence/bruteforce.png) |
| 2026-11-27 03:13 | Log `sshd`/`systemd-logind` dari Target Node diterima Security Onion | Blue Team | [`after syslog monitoring.png`](../blueteam/evidence/after%20syslog%20monitoring.png) |
| November 2026 | Hardening final 13/13 dan verifikasi kontrol | Blue Team | [`hardening_checklist.md`](../blueteam/hardening_checklist.md) |
| Belum dieksekusi | Eksekusi SQL injection dan SYN flood | Red Team | `[PERLU BUKTI]` |

### 4.1 Skenario 1 — Reconnaissance (Nmap)

**Ringkasan serangan:** Red Team melakukan pemindaian port dan service pada Target Node untuk memetakan attack surface. Perintah yang terdokumentasi:

```bash
nmap -O -sV -Pn -T4 192.168.15.2
nmap 192.168.15.0/29
```

**Bukti eksekusi:** [`../redteam/evidence/Reconnaissance - Port dan Service Scanning_2.png`](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png)

**Hasil pemindaian Target Node `192.168.15.2`:**

| Port | State | Service / Versi |
| ----- | ----- | ----- |
| `22/tcp` | Open | OpenSSH 10.0p2 Debian 7+deb13u4 |
| `53/tcp` | Open | dnsmasq 2.91 |
| `80/tcp` | Open | nginx 1.31.10 |
| `443/tcp` | Open | nginx 1.31.10 (SSL/HTTP) |
| `5432/tcp` | Tidak terlihat | PostgreSQL — konsisten dengan pembatasan UFW |

Hasil pemindaian gateway dan monitoring node:

| Host | Port Terbuka | Catatan |
| ----- | ----- | ----- |
| `192.168.15.1` (MikroTik CHR) | `21` FTP, `22` SSH, `23` Telnet, `53` DNS, `80` HTTP, `2000` Cisco SCCP, `8291` Winbox | Layanan manajemen gateway terekspos ke zona attacker |
| `192.168.15.3` (Security Onion) | `22` SSH | Akses manajemen monitoring node |

**Deteksi di Security Onion:** `[PERLU BUKTI]` — belum ada screenshot alert/Zeek/Suricata untuk aktivitas scan ini. Log Target Node sudah diterima melalui syslog setelah B.4, tetapi alert rule untuk mendeteksi port scanning belum didokumentasikan pada draft ini. Bagian ini harus diisi dengan screenshot alert Security Onion dan waktu kejadian.

**Klasifikasi insiden:**

| Aspek | Klasifikasi |
| ----- | ----- |
| **Kategori** | Reconnaissance |
| **Dampak fungsional** | None — tidak ada gangguan layanan |
| **Dampak informasi** | Information disclosure — enumerasi port, service, dan versi |
| **Recoverability** | Regular — tidak memerlukan pemulihan khusus |

**Analisis akar masalah:**

1. Port **53/tcp (dnsmasq)** terbuka dan tidak termasuk daftar layanan yang direncanakan. Jika DNS lokal tidak diperlukan, layanan ini harus dinonaktifkan atau dibatasi.
2. Gateway MikroTik CHR mengekspos **FTP, Telnet, Winbox, dan SCCP**. Layanan manajemen seharusnya hanya dapat diakses dari subnet manajemen, bukan dari zona attacker.
3. Port **5432** tidak terlihat dari zona attacker, konsisten dengan aturan UFW B.2. Ini menunjukkan kontrol pembatasan port sudah bekerja untuk layanan database.
4. Port **53 (DNS)** terbuka pada baseline scan. UFW tidak memiliki aturan allow eksplisit untuk 53, sehingga default deny seharusnya menutup port ini dari zona attacker setelah UFW aktif. Perlu scan ulang untuk verifikasi; jika DNS lokal dibutuhkan, batasi ke localhost/subnet internal.
5. Port **22** masih terlihat pada baseline scan. Setelah UFW diaktifkan, uji SSH dari `10.10.15.254` menghasilkan **connection timed out** (lihat [`after ufw enable.png`](../blueteam/evidence/after%20ufw%20enable.png)), sehingga perlu scan ulang untuk memastikan port 22 benar-benar tertutup dari zona attacker.
6. Aturan UFW **1883/tcp (MQTT)** masih tercatat pada screenshot baseline. Layanan MQTT tidak lagi digunakan, sehingga aturan tersebut perlu dihapus agar tidak menyisakan port yang tidak diperlukan.

---

### 4.2 Skenario 2 — Web/API (SQL Injection dan Credential Brute Force)

#### 4.2.1 SQL Injection (terencana)

**Ringkasan rencana:** Red Team akan menggunakan Burp Suite atau OWASP ZAP untuk mengintersepsi trafik HTTP pada endpoint login/API, menganalisis parameter input, dan menguji payload SQL injection untuk melihat apakah aplikasi mengeksekusi input sebagai perintah basis data.

**Status:** `[PERLU BUKTI]` — belum ada screenshot request/response Burp Suite, payload, atau hasil eksekusi. Bagian ini harus diisi dengan:

- Endpoint dan parameter yang diuji.
- Payload yang digunakan.
- Respons server (error SQL, bypass autentikasi, atau data yang berhasil diekstrak).
- Screenshot alert Security Onion/Nginx log jika terdeteksi.

**Deteksi di Security Onion:** `[PERLU BUKTI]` — belum ada alert yang terdokumentasi. Jika SQLi berhasil, dampak potensial adalah **confidentiality breach** pada data PostgreSQL dan **integrity loss** jika data diubah.

**Klasifikasi potensial:**

| Aspek | Klasifikasi |
| ----- | ----- |
| **Kategori** | Web Application Attack |
| **Dampak fungsional** | Medium–High — tergantung bypass autentikasi atau eksekusi query |
| **Dampak informasi** | Confidentiality/Integrity breach — data telemetry dan autentikasi |
| **Recoverability** | Regular/Supplemented — rotasi kredensial dan restore data jika perlu |

**Analisis akar masalah potensial:** validasi input yang lemah atau query yang tidak menggunakan parameterized statement. Mitigasi yang disarankan: validasi input, prepared statement, least privilege database, dan WAF.

#### 4.2.2 Credential Brute Force (temuan aktual)

**Ringkasan serangan:** Red Team menguji endpoint login API `http://192.168.15.2/api/auth/login` menggunakan perulangan `curl` dengan daftar password umum. Halaman login juga menampilkan kredensial contoh **`operator` / `operator123`** sehingga kredensial tersebut dapat diketahui tanpa brute force.

**Bukti eksekusi:** [`../redteam/evidence/bruteforce.png`](../redteam/evidence/bruteforce.png)

**Bukti kebocoran kredensial di UI:** [`../blueteam/evidence/before rate limiting akses login.png`](../blueteam/evidence/before%20rate%20limiting%20akses%20login.png) · [`../blueteam/evidence/after rate limiting login salah berkali kali.png`](../blueteam/evidence/after%20rate%20limiting%20login%20salah%20berkali%20kali.png)

**Hasil sebelum mitigasi:**

| Username | Password | HTTP Status |
| ----- | ----- | ----- |
| `operator` | `operator` | `401` |
| `operator` | `admin` | `401` |
| `operator` | `operator1` | `401` |
| `operator` | `operator2` | `401` |
| `operator` | `operator123` | **`200`** |

HTTP `200` mengindikasikan autentikasi berhasil dengan akun operator. Ini merupakan **unauthorized access** yang nyata pada kondisi baseline.

**Hasil setelah mitigasi:** Setelah fail2ban dan rate limiting diterapkan, seluruh percobaan login berulang ditolak dengan **HTTP 401**. Bukti: [`../blueteam/evidence/after fail2ban login website.png`](../blueteam/evidence/after%20fail2ban%20login%20website.png).

**Deteksi di Security Onion:** `[PERLU BUKTI]` — belum ada screenshot alert Security Onion untuk brute force. Log akses Nginx dan log fail2ban perlu dilampirkan untuk menunjukkan waktu, IP sumber, dan jumlah percobaan.

**Klasifikasi insiden:**

| Aspek | Klasifikasi |
| ----- | ----- |
| **Kategori** | Unauthorized Access (Web/API) |
| **Dampak fungsional** | Medium — autentikasi berhasil dengan akun operator |
| **Dampak informasi** | Confidentiality breach — data dashboard/telemetry berpotensi terbaca |
| **Recoverability** | Regular — rotasi kredensial, blokir IP, dan verifikasi akses |

**Analisis akar masalah:**

1. **Kredensial default ditampilkan pada halaman login.** Ini adalah kebocoran kredensial yang membuat brute force tidak diperlukan.
2. **Password lemah** (`operator123`) dan tidak ada kebijakan rotasi/kompleksitas.
3. **Belum ada rate limiting/fail2ban** pada kondisi baseline, sehingga percobaan berulang dapat dilakukan tanpa hambatan.
4. Setelah A.5 dan C.3, brute force berhasil diblokir, tetapi **kredensial yang ditampilkan di halaman login masih perlu dihapus** dan password harus dirotasi. Fail2ban tidak akan mencegah login yang menggunakan kredensial benar.

---

### 4.3 Skenario 3 — Availability (DoS)

**Ringkasan rencana:** Red Team akan mengirim SYN flood terkontrol menggunakan `hping3` ke port layanan web (80/443) pada Target Node untuk menguji ketahanan layanan dan efektivitas rate limiting/firewall.

**Status:** `[PERLU BUKTI]` — belum ada screenshot eksekusi `hping3`, grafik resource, atau hasil pengujian ketersediaan. Bagian ini harus diisi dengan:

- Perintah `hping3` yang digunakan.
- Durasi dan volume serangan.
- Kondisi layanan selama serangan (response time, error rate, akses pengguna sah).
- Screenshot alert Security Onion/Zeek conn log.
- Hasil setelah mitigasi (C.3 rate limiting, B.2 UFW, A.5 fail2ban).

**Deteksi di Security Onion:** `[PERLU BUKTI]` — belum ada alert yang terdokumentasi. Zeek `conn.log` dan Suricata diharapkan mencatat anomali SYN, tetapi bukti alert harus dilampirkan.

**Klasifikasi potensial:**

| Aspek | Klasifikasi |
| ----- | ----- |
| **Kategori** | Denial of Service (Availability) |
| **Dampak fungsional** | High — layanan web tidak tersedia bagi pengguna sah |
| **Dampak informasi** | None |
| **Recoverability** | Regular — layanan pulih setelah serangan berhenti dan limit diterapkan |

**Analisis akar masalah potensial:** layanan web terbuka untuk publik (80/443) dan belum memiliki pembatasan koneksi/request rate pada baseline. Mitigasi yang sudah tersedia: C.3 (`limit_req` dan `limit_conn`), B.2 (UFW), dan A.5 (fail2ban). Rekomendasi tambahan: SYN cookies, tuning backlog, dan rate limiting di sisi upstream.

---

## 5. Containment, Eradication & Recovery

Bagian ini merujuk pada **Tahap 4 Purple Team Loop (Respons/Mitigasi)**. Setiap skenario dipetakan ke kontrol yang sudah diterapkan atau direkomendasikan.

### 5.1 Reconnaissance

| Fase | Tindakan | Status | Bukti |
| ----- | ----- | ----- | ----- |
| **Containment** | Aktifkan UFW default deny; batasi port 22 dan 5432 ke subnet yang berwenang | Selesai | [`after membatasi open port.png`](../blueteam/evidence/after%20membatasi%20open%20port.png) |
| **Eradication** | Hapus aturan `1883/tcp` yang tidak lagi digunakan; batasi DNS 53 ke localhost/subnet internal; nonaktifkan dnsmasq jika tidak diperlukan; batasi layanan manajemen MikroTik (FTP, Telnet, Winbox, SCCP) ke subnet manajemen | Sebagian | `[PERLU BUKTI]` untuk penghapusan `1883/tcp`, pembatasan DNS 53, dan hardening gateway |
| **Recovery** | Scan ulang dari zona attacker; pastikan hanya port yang diizinkan yang terlihat | Sebagian | Baseline Nmap + uji SSH timeout; `[PERLU BUKTI]` untuk Nmap setelah UFW |

### 5.2 Web/API

| Fase | Tindakan | Status | Bukti |
| ----- | ----- | ----- | ----- |
| **Containment** | Aktifkan fail2ban dan rate limiting pada endpoint login/API | Selesai | [`after fail2ban login website.png`](../blueteam/evidence/after%20fail2ban%20login%20website.png) · [`penerapan rate limit...png`](../blueteam/evidence/penerapan%20rate%20limit%20untuk%20mencegah%20dos%20pada%20webserver.png) |
| **Eradication** | Rotasi password `operator`; hapus kredensial contoh dari halaman login; validasi input/prepared statement untuk SQLi; turunkan hak user database `mush` | Sebagian | `[PERLU BUKTI]` untuk rotasi password dan penghapusan kredensial di UI |
| **Recovery** | Verifikasi login dengan kredensial lama gagal; ulangi uji brute force dan SQLi; pantau log | Sebagian | Bukti 401 setelah fail2ban; `[PERLU BUKTI]` untuk SQLi |

### 5.3 Availability

| Fase | Tindakan | Status | Bukti |
| ----- | ----- | ----- | ----- |
| **Containment** | Terapkan `limit_req` dan `limit_conn` pada Nginx; aktifkan UFW | Selesai | [`penerapan rate limit...png`](../blueteam/evidence/penerapan%20rate%20limit%20untuk%20mencegah%20dos%20pada%20webserver.png) · [`after membatasi open port.png`](../blueteam/evidence/after%20membatasi%20open%20port.png) |
| **Eradication** | Tuning limit, aktifkan SYN cookies, dan batasi koneksi per IP | Sebagian | `[PERLU BUKTI]` untuk pengujian dan tuning |
| **Recovery** | Ulangi uji DoS; pastikan layanan tetap tersedia dan alert muncul | Belum | `[PERLU BUKTI]` |

---

## 6. Verification

Bagian ini merujuk pada **Tahap 5 Purple Team Loop (Verifikasi)**. Serangan yang sama harus diulang setelah mitigasi dan hasilnya dibandingkan dengan baseline.

| Skenario | Serangan Ulang | Hasil | Bukti |
| ----- | ----- | ----- | ----- |
| **Reconnaissance** | Nmap dari zona attacker setelah UFW | Port 5432 tidak terlihat; port 22 masih perlu diverifikasi ulang; port 53 perlu scan ulang | [`Reconnaissance...png`](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) · [`after ufw enable.png`](../blueteam/evidence/after%20ufw%20enable.png) |
| **Credential Brute Force** | Ulangi percobaan login berulang setelah fail2ban/rate limit | Seluruh percobaan ditolak `401` | [`after fail2ban login website.png`](../blueteam/evidence/after%20fail2ban%20login%20website.png) |
| **SQL Injection** | Ulangi payload SQLi setelah validasi input/prepared statement | `[PERLU BUKTI]` | `[PERLU BUKTI]` |
| **DoS** | Ulangi SYN flood setelah rate limiting | `[PERLU BUKTI]` | `[PERLU BUKTI]` |

**Catatan verifikasi:** untuk reconnaissance, bukti yang ada menunjukkan pembatasan port 5432 sudah efektif dan SSH dari zona attacker mengalami timeout setelah UFW. Port 53 dan aturan `1883/tcp` masih perlu diverifikasi/dibersihkan. Scan ulang dengan Nmap setelah seluruh perubahan belum dilampirkan. Untuk brute force, bukti 401 menunjukkan fail2ban/rate limit bekerja, tetapi kredensial default masih ditampilkan di halaman login sehingga verifikasi belum menutup seluruh akar masalah.

---

## 7. Post-Incident Activity / Lessons Learned

### 7.1 Yang Sudah Berhasil

1. **Hardening baseline 13/13 kontrol** selesai dengan bukti before/after.
2. **UFW** berhasil membatasi port 5432 dari zona attacker; port 22 dibatasi ke subnet manajemen/target. Aturan `1883/tcp` masih perlu dibersihkan karena MQTT tidak lagi digunakan.
3. **Fail2ban dan rate limiting** menolak percobaan login berulang (401).
4. **Syslog-ng** mengirimkan log Target Node ke Security Onion.
5. **HTTPS/TLS** aktif untuk domain `mush.home.arpa`.
6. **SSH key-based auth** dan penonaktifan password auth mengurangi risiko brute force SSH.

### 7.2 Gap dan Rekomendasi

| Gap | Dampak | Rekomendasi |
| ----- | ----- | ----- |
| Kredensial `operator/operator123` ditampilkan di halaman login | Attacker dapat login tanpa brute force | Hapus teks kredensial dari UI; rotasi password; terapkan kebijakan password kuat |
| Port 53 dnsmasq terbuka | Information disclosure / attack surface tambahan | Batasi DNS 53 ke localhost/subnet internal; nonaktifkan dnsmasq jika tidak dipakai |
| Aturan UFW `1883/tcp` (MQTT) masih ada | Port tidak terpakai tetap terbuka | Hapus aturan `1883/tcp`; verifikasi dengan `ufw status numbered` |
| Layanan manajemen MikroTik (FTP, Telnet, Winbox, SCCP) terekspos | Risiko compromise gateway | Nonaktifkan FTP/Telnet; batasi Winbox/SCCP ke subnet manajemen; gunakan SSH/API dengan autentikasi kuat |
| User database `mush` masih Superuser | Blast radius besar jika aplikasi disusupi | Buat role aplikasi least-privilege; pisahkan role migrasi dan runtime |
| SQLi dan DoS belum diuji | Cakupan pengujian belum lengkap | Eksekusi sesuai `attack_plan.md`; lampirkan bukti request/response dan alert |
| Alert Security Onion belum terdokumentasi | Deteksi tidak dapat dibuktikan | Buat alert rule untuk port scan, brute force, SQLi, dan SYN flood; lampirkan screenshot |
| `purple-team-log.md` belum tersedia sebagai file | Tahap 1–5 belum terdokumentasi formal | Isi log 5 tahap untuk ketiga skenario; tautkan bukti |
| Nmap setelah UFW belum dilampirkan | Verifikasi recon belum lengkap | Scan ulang dari zona attacker dan simpan hasilnya |

### 7.3 Rekomendasi untuk Sistem IoT Asli

- Terapkan hardening baseline yang sama pada server produksi: SSH key-based auth, firewall whitelist, update rutin, fail2ban, dan logging terpusat.
- Gunakan **secret management** untuk kredensial; jangan menampilkan atau menanam kredensial di frontend/repository.
- Terapkan **DNS hardening**: batasi port 53 ke localhost/subnet internal, nonaktifkan open resolver, dan gunakan DNSSEC bila memungkinkan.
- Terapkan **HTTPS/TLS hardening**: TLS 1.2/1.3, cipher suite kuat, HSTS, dan manajemen sertifikat yang valid.
- Gunakan **prepared statement** dan validasi input pada seluruh endpoint API.
- Terapkan **least privilege** pada user database aplikasi.
- Tambahkan **WAF/rate limiting** di depan dashboard dan API.
- Lakukan **uji beban/DoS** terkontrol dan siapkan prosedur incident response.

---

## 8. Lampiran

| Artefak | Tautan |
| ----- | ----- |
| Topologi jaringan | [`../design/topology.png`](../design/topology.png) |
| IP Plan | [`../design/ip_plan.md`](../design/ip_plan.md) |
| Deklarasi Tech Stack | [`../presentation-minggu9/tech_stack_declaration.md`](../presentation-minggu9/tech_stack_declaration.md) |
| Slide Minggu 9 | [`../presentation-minggu9/slides.pdf`](../presentation-minggu9/slides.pdf) |
| Hardening Checklist | [`../blueteam/hardening_checklist.md`](../blueteam/hardening_checklist.md) |
| Bukti hardening | [`../blueteam/evidence/`](../blueteam/evidence/) |
| Attack Plan | [`../redteam/attack_plan.md`](../redteam/attack_plan.md) |
| Bukti reconnaissance | [`../redteam/evidence/Reconnaissance - Port dan Service Scanning_2.png`](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) |
| Bukti brute force | [`../redteam/evidence/bruteforce.png`](../redteam/evidence/bruteforce.png) |
| Purple Team Log | `[PERLU BUKTI]` — `docs/purple-team-log.md` belum tersedia sebagai file |
| Logbook kelompok | [`../README.md`](../README.md) |
| Video demo | [`README.md`](README.md) |

### Bukti Hardening Utama

| Kontrol | Before | After |
| ----- | ----- | ----- |
| **A.1** SSH root login | [`before menonaktifkan ssh root login.png`](../blueteam/evidence/before%20menonaktifkan%20ssh%20root%20login.png) | [`after menonaktifkan ssh root login.png`](../blueteam/evidence/after%20menonaktifkan%20ssh%20root%20login.png) |
| **A.5** Fail2ban | [`before konfigurasi fail2ban.png`](../blueteam/evidence/before%20konfigurasi%20fail2ban.png) | [`after fail2ban login website.png`](../blueteam/evidence/after%20fail2ban%20login%20website.png) |
| **B.2** Pembatasan port | [`before ufw aktif.png`](../blueteam/evidence/before%20ufw%20aktif.png) | [`after membatasi open port.png`](../blueteam/evidence/after%20membatasi%20open%20port.png) |
| **B.4** Syslog terpusat | [`before syslog monitoring.png`](../blueteam/evidence/before%20syslog%20monitoring.png) | [`after syslog monitoring.png`](../blueteam/evidence/after%20syslog%20monitoring.png) |
| **C.1** Permission `.env` | [`before .env dibatasi hak aksesnya.png`](../blueteam/evidence/before%20.env%20dibatasi%20hak%20aksesnya.png) | [`after .env dibatasi hak aksesnya.png`](../blueteam/evidence/after%20.env%20dibatasi%20hak%20aksesnya.png) |
| **C.2** User PostgreSQL | [`before hapus user dan password default postgres.png`](../blueteam/evidence/before%20hapus%20user%20dan%20password%20default%20postgres.png) | [`after hapus user postgres.png`](../blueteam/evidence/after%20hapus%20user%20postgres.png) · [`after menghapus default user postgres dan membuat user khusus aplikasi.png`](../blueteam/evidence/after%20menghapus%20default%20user%20postgres%20dan%20membuat%20user%20khusus%20aplikasi.png) |
| **C.3** Rate limiting | [`before rate limiting akses login.png`](../blueteam/evidence/before%20rate%20limiting%20akses%20login.png) | [`after rate limiting login salah berkali kali.png`](../blueteam/evidence/after%20rate%20limiting%20login%20salah%20berkali%20kali.png) |
| **C.4** HTTPS/TLS | [`before konfigurasi ssl.png`](../blueteam/evidence/before%20konfigurasi%20ssl.png) | [`after konfigurasi ssl dan domain.png`](../blueteam/evidence/after%20konfigurasi%20ssl%20dan%20domain.png) |

Daftar lengkap 13 kontrol dan seluruh bukti before/after tersedia di [`../blueteam/hardening_checklist.md`](../blueteam/hardening_checklist.md).

---

**Catatan akhir:** draft ini sudah mengikuti struktur Incident Report pada Panduan PBL Minggu 14–15 (mengacu pada siklus NIST SP 800-61r2). Versi Word tersedia di [`incident_report_draft.docx`](incident_report_draft.docx); bagian yang bertanda `[PERLU BUKTI]` harus dilengkapi dengan screenshot/output asli sebelum dokumen difinalkan menjadi `incident_report.pdf`.
