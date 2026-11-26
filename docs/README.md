# Logbook PBL Keamanan Siber - Kelompok 15

**TEK1314 Keamanan Siber** | Kelas A | Simulated SOC Engagement — Backend Sistem IoT (MUSH)

Target Node `192.168.15.2` (`target-kel15` / `target-mush`) | Monitoring Node `192.168.15.3` (Security Onion)

## Anggota & Peran

| Nama | NIM | Peran | 
| ----- | ----- | ----- | 
| Muhammad Nabeel Ar'Rafi | J0404241028 | Lead | 
| Christian Leonardo Setiawan | J0404241084 | Red Team | 
| Muhammad Ilham Firdaus | J0404241092 | Blue Team | 
| Tia Nurhasanah | J0404241035 | Blue Team | 

## Timeline Pengerjaan

| Minggu | Fokus | Catatan | Bukti / Deliverable | 
| ----- | ----- | ----- | ----- | 
| 1–3 | Setup CyberOps VM dan Security Onion | Instalasi di laptop utama; backup di laptop Christian dengan RAM 4 GB | [cyberops_VM.png](laptop_utama/cyberops_VM.png) · [SecurityOnion_VM.png](laptop_utama/SecurityOnion_VM.png) · [cyberops_vm.jpeg](laptop_backup/cyberops_vm.jpeg) · [security_onion_vm.jpeg](laptop_backup/security_onion_vm.jpeg) | 
| 4 | Topologi dan IP plan | Zona Attacker/Target/Monitoring; VLSM subnet /24 dan /29; gateway implementasi MikroTik CHR | [topology.png](design/topology.png) · [ip_plan.md](design/ip_plan.md) | 
| 5–6 | Praktikum | Belum ada tambahan deliverable proyek | — | 
| 7–8 | UTS | UTS praktikum dan UTS | — | 
| 9 | Checkpoint Fase 1→2 | Checklist hardening awal, deklarasi tech stack, attack plan 3 skenario | [hardening_checklist.md](blueteam/hardening_checklist.md) · [tech_stack_declaration.md](presentation-minggu9/tech_stack_declaration.md) · [attack_plan.md](redteam/attack_plan.md) · [slides.pdf](presentation-minggu9/slides.pdf) | 
| 10–11 | Uji coba Purple Team Loop | Eksekusi 3 skenario: serang, deteksi, analisis, respons, verifikasi | [bruteforce.png](redteam/evidence/bruteforce.png) · [Reconnaissance - Port dan Service Scanning_2.png](redteam/evidence/Reconnaissance%20-%20Port%20dan%20Service%20Scanning_2.png) · [folder evidence](redteam/evidence/) | 
| 12–13 | Hardening akhir, pembuatan laporan, persiapan presentasi | Seluruh 13 kontrol hardening selesai dengan bukti before/after; draft incident report (Markdown + Word) dan slide presentasi disusun | [hardening_checklist.md](blueteam/hardening_checklist.md) · [incident_report_draft.md](final/incident_report_draft.md) · [incident_report_draft.docx](final/incident_report_draft.docx) · [final/README.md](final/README.md) | 

## Status Deliverable

| Deliverable | Status | Tautan | 
| ----- | ----- | ----- | 
| Topologi dan IP plan | selesai | [topology.png](design/topology.png) · [ip_plan.md](design/ip_plan.md) | 
| Deklarasi tech stack | selesai | [tech_stack_declaration.md](presentation-minggu9/tech_stack_declaration.md) | 
| Slide presentasi Minggu 9 | selesai | [slides.pdf](presentation-minggu9/slides.pdf) | 
| Hardening checklist dan bukti | selesai — 13/13 kontrol | [hardening_checklist.md](blueteam/hardening_checklist.md) | 
| Attack plan Fase 2 | selesai — 3 skenario | [attack_plan.md](redteam/attack_plan.md) | 
| Purple team log | bukti sementara di evidence red team; log 5 tahap menyusul | [redteam/evidence/](redteam/evidence/) | 
| Incident Report | draft tersedia (Markdown + Word); final setelah bukti SQLi/DoS lengkap | [incident_report_draft.md](final/incident_report_draft.md) · [incident_report_draft.docx](final/incident_report_draft.docx) | 
| Vulnerability Assessment Report | belum, disusun Minggu 12–13 | — | 

## Isi Repositori

- [`docs/design/`](design/) — topologi dan IP plan
- [`docs/laptop_utama/`](laptop_utama/) dan [`docs/laptop_backup/`](laptop_backup/) — bukti setup VM
- [`docs/presentation-minggu9/`](presentation-minggu9/) — deklarasi tech stack dan slide
- [`docs/blueteam/`](blueteam/) — checklist hardening dan bukti before/after
- [`docs/redteam/`](redteam/) — attack plan dan bukti serangan
- [`docs/final/`](final/) — draft incident report (Markdown + Word), aset diagram/template, laporan akhir, dan video demo

**Catatan:** `docs/purple-team-log.md` belum dibuat; bukti sementara tersimpan di [`docs/redteam/evidence/`](redteam/evidence/).
