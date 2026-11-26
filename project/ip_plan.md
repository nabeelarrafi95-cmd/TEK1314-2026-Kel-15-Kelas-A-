# Skema IP dan Arsitektur Jaringan (IP Plan)

**Deskripsi Skenario:**
Simulasi serangan dari jaringan eksternal (Internet/Attacker Zone) menuju server target (DMZ/Lokal Zone) yang menjalankan layanan Web/HTTPS, Database (PostgreSQL), dan DNS lokal. Seluruh lalu lintas jaringan, termasuk upaya eksploitasi, dipantau secara terpusat menggunakan NIDS (Security Onion).

> **Catatan implementasi:** Gambar topologi dan file Packet Tracer hanya merupakan ilustrasi desain. Implementasi gateway pada lab menggunakan **MikroTik CHR** (`192.168.15.1` / `10.10.15.1`).

## Tabel Alokasi IP Address

| Hostname (Role) | IP Address | Subnet Mask | Default Gateway | OS Direncanakan | Open Ports / Services | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Target-Server** (Korban) | `192.168.15.2` | `255.255.255.248` (/29) | `192.168.15.1` | Debian 13 | 22 (SSH), 53 (DNS), 80/443 (Web/HTTPS), 5432 (PostgreSQL) | 
| **Monitoring Node** (NIDS) | `192.168.15.3` | `255.255.255.248` (/29) | `192.168.15.1` | Security Onion | \- (SPAN/Promiscuous Mode) | 
| **Attacker-PC** (Penyerang) | `10.10.15.254` | `255.255.255.0` (/24) | `10.10.15.1` | Kali Linux | \- (Menjalankan Attacking Tools) | 
| **Router Gateway** | `ether1: 192.168.15.1`  `ether2: 10.10.15.1` | `/29`  `/24` | \- | MikroTik CHR | Routing  | 

## Konfigurasi Khusus Jaringan

> Konfigurasi switch di bawah ini merupakan ilustrasi desain pada Packet Tracer. Implementasi lab menggunakan **MikroTik CHR** sebagai gateway; detail port switch mengikuti lingkungan virtualisasi yang dipakai.

Untuk memastikan **Monitoring Node** dapat mendeteksi serangan dari **Attacker-PC** ke **Target-Server**, switch pada desain Packet Tracer diatur dengan fitur SPAN (*Port Mirroring*) dengan konfigurasi berikut:

* **Source Port:** `Fa0/1` (Arah Target Server)

* **Destination Port:** `Fa0/2` (Arah Monitoring Node)