# Laporan Insiden Keamanan Siber

## Simulasi SOC Engagement — Sistem MUSH (Monitoring Fermentasi Berbasis IoT)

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

**Versi Word:** [incident_report_draft.docx](incident_report_draft.docx)

---

## 1. Ringkasan Eksekutif

Laporan ini membahas simulasi insiden keamanan pada replika backend sistem **MUSH (Monitoring Fermentasi Berbasis IoT)** yang dijalankan Kelompok 15. Target Node adalah server **Debian 13** `192.168.15.2` yang menyediakan SSH (22), DNS lokal (53), web dashboard Nginx/React (80/443), dan PostgreSQL (5432). Monitoring dilakukan menggunakan **Security Onion** `192.168.15.3`, sedangkan Red Team beroperasi dari **Kali Linux** `10.10.15.254` melalui gateway **MikroTik CHR**.

Pengujian yang dilakukan mencakup **reconnaissance** dengan Nmap, uji **credential brute force** pada endpoint login, dan hardening baseline. SQL injection dan SYN flood belum diimplementasikan pada siklus ini, sehingga laporan tidak memuat hasil untuk kedua skenario tersebut.

Temuan utama:

- Baseline Nmap menemukan port **22, 53, 80, dan 443** terbuka pada Target Node; port **5432** tidak terlihat dari zona attacker.
- Halaman login menampilkan kredensial default **`operator` / `operator123`**; uji brute force berhasil memperoleh **HTTP 200** sebelum fail2ban diaktifkan.
- Setelah fail2ban dan rate limiting diterapkan, seluruh percobaan login berulang ditolak dengan **HTTP 401**.
- Gateway MikroTik CHR mengekspos **FTP (21), Telnet (23), Winbox (8291), dan SCCP (2000)**; port **53 dnsmasq** pada target terbuka pada baseline meskipun tidak memiliki aturan allow eksplisit di UFW.
- Hardening baseline **13/13 kontrol** telah selesai. Nmap setelah UFW belum dijalankan, sehingga verifikasi akhir pembatasan port belum lengkap.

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

Zona target menggunakan subnet `192.168.15.0/29`, sedangkan zona attacker menggunakan `10.10.15.0/24`. Topologi Packet Tracer asli tersedia di [topology.png](../design/topology.png) dan skema IP lengkap di [ip_plan.md](../design/ip_plan.md).

**Catatan:** implementasi gateway pada lab menggunakan **MikroTik CHR**; antarmuka yang dipakai adalah `ether1` (zona target) dan `ether2` (zona attacker).

### 2.3 Attack Surface

Berdasarkan deklarasi tech stack dan hasil reconnaissance:

| Port | Layanan | Eksposur | Catatan |
| ----- | ----- | ----- | ----- |
| `22/tcp` | SSH | Terbatas | Hanya dari subnet manajemen `192.168.56.0/24` dan subnet target `192.168.15.0/29` |
| `53/tcp` | DNS dnsmasq | Lokal/internal | Resolusi nama `mush.home.arpa`; ditemukan terbuka pada baseline dan belum dibatasi ke localhost/subnet internal |
| `80/tcp` | HTTP Nginx | Publik | Diarahkan ke HTTPS |
| `443/tcp` | HTTPS Nginx | Publik | TLS untuk `mush.home.arpa` |
| `5432/tcp` | PostgreSQL | Terbatas | Hanya dari subnet target `192.168.15.0/29` |

**Catatan:** MQTT (port `1883`) tidak digunakan. Aturan UFW `1883/tcp` masih ada pada screenshot baseline dan belum dihapus.

Gateway MikroTik CHR juga memiliki layanan manajemen yang terlihat dari hasil scan: FTP (21), Telnet (23), Winbox (8291), dan SCCP (2000). Layanan tersebut tidak termasuk dalam daftar port yang diizinkan pada Target Node dan menjadi temuan terpisah pada Bagian 4.1.

---

## 3. Preparation

### 3.1 Hardening Baseline

Sebelum simulasi serangan, Blue Team menerapkan **13 kontrol hardening** pada Target Node. Ringkasan status:

| Kategori | Kontrol | Selesai | Bukti |
| ----- | ----- | ----- | ----- |
| **A. Access & Authentication** | A.1–A.5 | 5/5 | [hardening_checklist.md](../blueteam/hardening_checklist.md) |
| **B. Service & Attack Surface** | B.1–B.4 | 4/4 | [hardening_checklist.md](../blueteam/hardening_checklist.md) |
| **C. Data & Application** | C.1–C.4 | 4/4 | [hardening_checklist.md](../blueteam/hardening_checklist.md) |
| **Total** |  | **13/13** |  |

Kontrol kunci yang relevan untuk laporan insiden:

- **A.1–A.4:** root login SSH dinonaktifkan, autentikasi berbasis key diaktifkan, password authentication dimatikan, dan `MaxAuthTries` dibatasi menjadi 3.
- **A.5:** fail2ban aktif untuk SSH dan login web; percobaan gagal berulang diblokir.
- **B.1–B.2:** UFW aktif dengan kebijakan default deny incoming; hanya port 80/443 yang terbuka publik, sedangkan 22 dan 5432 dibatasi ke subnet tertentu. DNS 53 belum dibatasi dan aturan `1883/tcp` (MQTT) belum dihapus.
- **B.3:** paket Debian 13 diperbarui dan di-upgrade.
- **B.4:** syslog-ng mengirimkan log audit Target Node ke Security Onion.
- **C.1:** permission file `.env` dibatasi menjadi `640`.
- **C.2:** role default `postgres` dan kredensial `postgres/postgres` dihapus; aplikasi memakai user khusus `mush`.
- **C.3:** rate limiting Nginx diterapkan pada endpoint login, API umum, ingest, dan halaman. Nilai yang dipakai: `api_login 10r/m`, `api_general 5r/s`, `api_ingest 3r/s`, `page 5r/s`, dan `limit_conn 5`.
- **C.4:** HTTPS/TLS aktif untuk domain `mush.home.arpa`.

**Catatan residual risk:** bukti [after menghapus default user postgres dan membuat user khusus aplikasi.png](../blueteam/evidence/after%20menghapus%20default%20user%20postgres%20dan%20membuat%20user%20khusus%20aplikasi.png) menunjukkan user `mush` masih memiliki atribut **Superuser**. Untuk prinsip least privilege, role aplikasi sebaiknya diturunkan ke hak minimum yang dibutuhkan. Rekomendasi ini dicatat pada Bagian 7.

### 3.2 Baseline Traffic dan Logging

Security Onion menerima log dari Target Node melalui syslog. Bukti [after syslog monitoring.png](../blueteam/evidence/after%20syslog%20monitoring.png) menunjukkan log `sshd` dan `systemd-logind` dari `192.168.15.2` sudah masuk ke collector. Sebelum konfigurasi, dashboard Kibana masih kosong ([before syslog monitoring.png](../blueteam/evidence/before%20syslog%20monitoring.png)) dan direktori konfigurasi `syslog-ng/conf.d/` belum berisi konfigurasi ([before monitoring log di security onion.png](../blueteam/evidence/before%20monitoring%20log%20di%20security%20onion.png)).

---

## 4. Detection & Analysis

Pengujian yang berhasil dieksekusi adalah reconnaissance dan credential brute force. SQL injection dan SYN flood belum diimplementasikan, sehingga laporan ini tidak memuat hasil untuk kedua skenario tersebut.

**Kronologi singkat:**

| Waktu | Aktivitas | Aktor | Bukti |
| ----- | ----- | ----- | ----- |
| 2026-11-26 16:05 | Pemindaian Nmap pada `192.168.15.2` dan `192.168.15.0/29` | Red Team | [Reconnaissance...png](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) |
| November 2026 | Uji credential brute force pada endpoint login | Red Team | [bruteforce.png](../redteam/evidence/bruteforce.png) |
| 2026-11-27 03:13 | Log `sshd`/`systemd-logind` dari Target Node diterima Security Onion | Blue Team | [after syslog monitoring.png](../blueteam/evidence/after%20syslog%20monitoring.png) |
| November 2026 | Hardening final 13/13 dan verifikasi kontrol | Blue Team | [hardening_checklist.md](../blueteam/hardening_checklist.md) |

### 4.1 Skenario 1 — Reconnaissance (Nmap)

**Ringkasan serangan:** Red Team melakukan pemindaian port dan service pada Target Node untuk memetakan attack surface. Perintah yang terdokumentasi:

```bash
nmap -O -sV -Pn -T4 192.168.15.2
nmap 192.168.15.0/29
```

**Bukti eksekusi:** [Reconnaissance - Port dan Service Scanning_2.png](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png)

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

**Deteksi di Security Onion:** log dari Target Node sudah masuk ke collector melalui syslog (lihat Bagian 4.4). Rule alert khusus port scanning belum diimplementasikan, sehingga tidak ada alert otomatis yang diklaim untuk aktivitas ini.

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
4. Port **53 (DNS)** terbuka pada baseline scan. UFW tidak memiliki aturan allow eksplisit untuk 53. Nmap setelah UFW belum dijalankan, sehingga status akhir port ini belum diverifikasi.
5. Port **22** masih terlihat pada baseline scan. Setelah UFW diaktifkan, uji SSH dari `10.10.15.254` menghasilkan **connection timed out** (lihat [after ufw enable.png](../blueteam/evidence/after%20ufw%20enable.png)). Nmap setelah UFW belum dijalankan, sehingga port 22 belum diverifikasi ulang.
6. Aturan UFW **1883/tcp (MQTT)** masih tercatat pada screenshot baseline. Layanan MQTT tidak lagi digunakan, tetapi aturan tersebut belum dihapus.

---

### 4.2 Skenario 2 — Web/API (SQL Injection dan Credential Brute Force)

#### 4.2.1 SQL Injection (belum diimplementasikan)

Pengujian SQL injection belum diimplementasikan. Rencana pengujian ada di [attack_plan.md](../redteam/attack_plan.md), tetapi tidak ada request/response, payload, atau alert yang dapat dilaporkan. Karena itu, laporan ini tidak menyimpulkan adanya kerentanan SQL injection pada aplikasi.

#### 4.2.2 Credential Brute Force (temuan aktual)

**Ringkasan serangan:** Red Team menguji endpoint login API `http://192.168.15.2/api/auth/login` menggunakan perulangan `curl` dengan daftar password umum. Halaman login juga menampilkan kredensial contoh **`operator` / `operator123`** sehingga kredensial tersebut dapat diketahui tanpa brute force.

**Bukti eksekusi:** [bruteforce.png](../redteam/evidence/bruteforce.png)

**Bukti kebocoran kredensial di UI:** [before rate limiting akses login.png](../blueteam/evidence/before%20rate%20limiting%20akses%20login.png) · [after rate limiting login salah berkali kali.png](../blueteam/evidence/after%20rate%20limiting%20login%20salah%20berkali%20kali.png)

**Hasil sebelum mitigasi:**

| Username | Password | HTTP Status |
| ----- | ----- | ----- |
| `operator` | `operator` | `401` |
| `operator` | `admin` | `401` |
| `operator` | `operator1` | `401` |
| `operator` | `operator2` | `401` |
| `operator` | `operator123` | **`200`** |

HTTP `200` mengindikasikan autentikasi berhasil dengan akun operator. Ini merupakan **unauthorized access** yang nyata pada kondisi baseline.

**Hasil setelah mitigasi:** Setelah fail2ban dan rate limiting diterapkan, seluruh percobaan login berulang ditolak dengan **HTTP 401**. Bukti: [after fail2ban login website.png](../blueteam/evidence/after%20fail2ban%20login%20website.png).

**Deteksi di Security Onion:** log aktivitas login dari Target Node masuk ke collector (Bagian 4.4). Rule alert otomatis untuk brute force belum diimplementasikan, sehingga laporan ini tidak mengklaim alert otomatis untuk percobaan login.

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
4. Setelah A.5 dan C.3, brute force berhasil diblokir, tetapi **kredensial yang ditampilkan di halaman login belum dihapus** dan password belum dirotasi. Fail2ban tidak akan mencegah login yang menggunakan kredensial benar.

---

### 4.3 Skenario 3 — Availability (DoS) (belum diimplementasikan)

Pengujian SYN flood belum diimplementasikan. Tidak ada data availability, grafik resource, atau alert yang dapat dilaporkan. Rate limiting Nginx (C.3) dan UFW (B.2) sudah dikonfigurasi sebagai mitigasi, tetapi efektivitasnya belum diuji dengan serangan.

### 4.4 Log dan Alert Security Onion

Security Onion menerima log dari Target Node melalui syslog. Screenshot berikut menunjukkan log `sshd` dan `systemd-logind` dari `192.168.15.2` yang masuk ke collector. Log ini digunakan sebagai bukti aliran log/alert pada laporan.

Rule alert otomatis untuk Nmap, brute force, SQL injection, dan SYN flood belum diimplementasikan. Dengan demikian, laporan ini tidak mengklaim adanya alert otomatis untuk serangan-serangan tersebut.

---

## 5. Containment, Eradication & Recovery

Bagian ini memetakan tindakan respons untuk skenario yang sudah dijalankan. Untuk SQL injection dan SYN flood yang belum diimplementasikan, statusnya dicatat sebagai belum diimplementasikan.

### 5.1 Reconnaissance

| Fase | Tindakan | Status | Bukti |
| ----- | ----- | ----- | ----- |
| **Containment** | Aktifkan UFW default deny; batasi port 22 dan 5432 ke subnet yang berwenang | Selesai | [after membatasi open port.png](../blueteam/evidence/after%20membatasi%20open%20port.png) |
| **Eradication** | Hapus aturan `1883/tcp`; batasi DNS 53 ke localhost/subnet internal; batasi layanan manajemen MikroTik (FTP, Telnet, Winbox, SCCP) ke subnet manajemen | Belum diimplementasikan | — |
| **Recovery** | Scan ulang dari zona attacker; pastikan hanya port yang diizinkan yang terlihat | Sebagian | Baseline Nmap + uji SSH timeout; Nmap setelah UFW belum dijalankan |

### 5.2 Web/API

| Fase | Tindakan | Status | Bukti |
| ----- | ----- | ----- | ----- |
| **Containment** | Aktifkan fail2ban dan rate limiting pada endpoint login/API | Selesai | [after fail2ban login website.png](../blueteam/evidence/after%20fail2ban%20login%20website.png) · [penerapan rate limit...png](../blueteam/evidence/penerapan%20rate%20limit%20untuk%20mencegah%20dos%20pada%20webserver.png) |
| **Eradication** | Rotasi password `operator`; hapus kredensial contoh dari halaman login; validasi input/prepared statement untuk SQLi; turunkan hak user database `mush` | Belum diimplementasikan | — |
| **Recovery** | Verifikasi login dengan kredensial lama gagal; ulangi uji brute force; pantau log | Sebagian | Bukti 401 setelah fail2ban; SQL injection belum diimplementasikan |

### 5.3 Availability

| Fase | Tindakan | Status | Bukti |
| ----- | ----- | ----- | ----- |
| **Containment** | Terapkan `limit_req` dan `limit_conn` pada Nginx; aktifkan UFW | Selesai | [penerapan rate limit...png](../blueteam/evidence/penerapan%20rate%20limit%20untuk%20mencegah%20dos%20pada%20webserver.png) · [after membatasi open port.png](../blueteam/evidence/after%20membatasi%20open%20port.png) |
| **Eradication** | Tuning limit, aktifkan SYN cookies, dan batasi koneksi per IP | Belum diimplementasikan | — |
| **Recovery** | Ulangi uji DoS; pastikan layanan tetap tersedia dan alert muncul | Belum diimplementasikan | — |

---

## 6. Verification

Bagian ini merujuk pada **Tahap 5 Purple Team Loop (Verifikasi)**. Serangan yang sama harus diulang setelah mitigasi dan hasilnya dibandingkan dengan baseline.

| Skenario | Serangan Ulang | Hasil | Bukti |
| ----- | ----- | ----- | ----- |
| **Reconnaissance** | Nmap dari zona attacker setelah UFW | Port 5432 tidak terlihat; port 22 dan 53 belum diverifikasi ulang karena Nmap setelah UFW belum dijalankan | [Reconnaissance...png](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) · [after ufw enable.png](../blueteam/evidence/after%20ufw%20enable.png) |
| **Credential Brute Force** | Ulangi percobaan login berulang setelah fail2ban/rate limit | Seluruh percobaan ditolak `401` | [after fail2ban login website.png](../blueteam/evidence/after%20fail2ban%20login%20website.png) |

SQL injection dan SYN flood belum diimplementasikan, sehingga tidak ada hasil verifikasi untuk kedua skenario tersebut.

**Catatan verifikasi:** untuk reconnaissance, bukti yang ada menunjukkan pembatasan port 5432 sudah efektif dan SSH dari zona attacker mengalami timeout setelah UFW. Nmap setelah UFW belum dijalankan, sehingga port 22 dan 53 belum diverifikasi ulang. Untuk brute force, bukti 401 menunjukkan fail2ban/rate limit bekerja, tetapi kredensial default masih ditampilkan di halaman login sehingga verifikasi belum menutup seluruh akar masalah.

---

## 7. Post-Incident Activity / Lessons Learned

### 7.1 Yang Sudah Berhasil

1. **Hardening baseline 13/13 kontrol** selesai dengan bukti before/after.
2. **UFW** berhasil membatasi port 5432 dari zona attacker; port 22 dibatasi ke subnet manajemen/target. Aturan `1883/tcp` belum dihapus karena MQTT tidak lagi digunakan.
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

SQL injection dan SYN flood belum diimplementasikan pada siklus ini. Rencana pengujiannya tercatat di [attack_plan.md](../redteam/attack_plan.md) dan dapat dilakukan pada siklus berikutnya.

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
| Topologi jaringan | [topology.png](../design/topology.png) |
| IP Plan | [ip_plan.md](../design/ip_plan.md) |
| Deklarasi Tech Stack | [tech_stack_declaration.md](../presentation-minggu9/tech_stack_declaration.md) |
| Slide Minggu 9 | [slides.pdf](../presentation-minggu9/slides.pdf) |
| Hardening Checklist | [hardening_checklist.md](../blueteam/hardening_checklist.md) |
| Bukti hardening | [evidence/](../blueteam/evidence/) |
| Bukti log Security Onion | [after syslog monitoring.png](../blueteam/evidence/after%20syslog%20monitoring.png) |
| Attack Plan | [attack_plan.md](../redteam/attack_plan.md) |
| Bukti reconnaissance | [Reconnaissance - Port dan Service Scanning_2.png](../redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) |
| Bukti brute force | [bruteforce.png](../redteam/evidence/bruteforce.png) |
| Logbook kelompok | [README.md](../README.md) |
| Video demo | [README.md](README.md) |

### Bukti Hardening Utama

| Kontrol | Before | After |
| ----- | ----- | ----- |
| **A.1** SSH root login | [before menonaktifkan ssh root login.png](../blueteam/evidence/before%20menonaktifkan%20ssh%20root%20login.png) | [after menonaktifkan ssh root login.png](../blueteam/evidence/after%20menonaktifkan%20ssh%20root%20login.png) |
| **A.5** Fail2ban | [before konfigurasi fail2ban.png](../blueteam/evidence/before%20konfigurasi%20fail2ban.png) | [after fail2ban login website.png](../blueteam/evidence/after%20fail2ban%20login%20website.png) |
| **B.2** Pembatasan port | [before ufw aktif.png](../blueteam/evidence/before%20ufw%20aktif.png) | [after membatasi open port.png](../blueteam/evidence/after%20membatasi%20open%20port.png) |
| **B.4** Syslog terpusat | [before syslog monitoring.png](../blueteam/evidence/before%20syslog%20monitoring.png) | [after syslog monitoring.png](../blueteam/evidence/after%20syslog%20monitoring.png) |
| **C.1** Permission `.env` | [before .env dibatasi hak aksesnya.png](../blueteam/evidence/before%20.env%20dibatasi%20hak%20aksesnya.png) | [after .env dibatasi hak aksesnya.png](../blueteam/evidence/after%20.env%20dibatasi%20hak%20aksesnya.png) |
| **C.2** User PostgreSQL | [before hapus user dan password default postgres.png](../blueteam/evidence/before%20hapus%20user%20dan%20password%20default%20postgres.png) | [after hapus user postgres.png](../blueteam/evidence/after%20hapus%20user%20postgres.png) · [after menghapus default user postgres dan membuat user khusus aplikasi.png](../blueteam/evidence/after%20menghapus%20default%20user%20postgres%20dan%20membuat%20user%20khusus%20aplikasi.png) |
| **C.3** Rate limiting | [before rate limiting akses login.png](../blueteam/evidence/before%20rate%20limiting%20akses%20login.png) | [after rate limiting login salah berkali kali.png](../blueteam/evidence/after%20rate%20limiting%20login%20salah%20berkali%20kali.png) |
| **C.4** HTTPS/TLS | [before konfigurasi ssl.png](../blueteam/evidence/before%20konfigurasi%20ssl.png) | [after konfigurasi ssl dan domain.png](../blueteam/evidence/after%20konfigurasi%20ssl%20dan%20domain.png) |

Daftar lengkap 13 kontrol dan seluruh bukti before/after tersedia di [hardening_checklist.md](../blueteam/hardening_checklist.md). Dokumentasi screenshot lengkap ada di Lampiran A.

---

**Catatan akhir:** laporan ini disusun berdasarkan artefak dan pengujian yang tersedia. SQL injection dan SYN flood belum diimplementasikan.
