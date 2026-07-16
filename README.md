# 🖥️ Lab Modul A — Simulator LKS ITNS 2026

Simulator lab jaringan **interaktif berbasis web** untuk persiapan **LKS IT Network Systems Administration (ITNS) 2026**. Berjalan 100% di browser — **tanpa VM, tanpa instalasi, tanpa server**. Cukup buka satu file HTML dan langsung latihan!

![Status](https://img.shields.io/badge/status-aktif-brightgreen) ![Lisensi](https://img.shields.io/badge/lisensi-gratis-blue) ![Platform](https://img.shields.io/badge/platform-browser-orange)

## ✨ Fitur

- **7 node simulasi** dalam satu topologi: `lnx01-gw` · `lnx2` · `lnx2b` · `dc01 (AD)` · `winclt` · `partner01` · `linclt`
- **Terminal simulasi** Linux (bash) dan Windows (cmd) dengan output realistis
- **4 sesi latihan** dengan total **23 tugas** dan **180 poin**
- **Skor real-time** — poin otomatis bertambah saat tugas berhasil
- **Hint di setiap tugas** kalau mentok
- **Tab Topologi** lengkap dengan tabel IP semua node
- **Timer mode ujian** untuk simulasi kondisi lomba
- Quick command bar untuk mempercepat pengetikan perintah

## 📚 Materi yang Dipelajari

### Sesi 1 — Gateway Linux (45 pts)
Menjadikan `lnx01` sebagai gateway dua interface (WAN `203.0.113.6/30`, LAN `192.168.1.1/24`):
verifikasi interface, konfigurasi IP permanen via **Netplan**, **IP forwarding**, **NAT masquerade** dengan iptables, dan tes koneksi internet.

### Sesi 2 — Server Linux & Windows (70 pts)
Konfigurasi IP `lnx2` dan `lnx2b`, mengaktifkan **DNS Server** dan **Active Directory Domain Services** (`LAB.LOCAL`) di `dc01`, **join domain** Windows client, verifikasi layanan (port 53/88/389), dan tes DNS resolution dengan `nslookup`.

### Sesi 3 — Integrasi Linux ke AD (40 pts)
Menggabungkan `lnx2` ke domain `LAB.LOCAL`: sinkronisasi **NTP**, verifikasi DNS, **realm join**, verifikasi user AD dengan `id`/`getent`, dan pengecekan konfigurasi **SSSD**.

### Sesi 4 — Koneksi Partner ↔ Main (25 pts)
**Static routing** antar jaringan: menambah route di `partner01` ke jaringan main via `lnx01`, lalu verifikasi konektivitas end-to-end dengan `ping` dan `traceroute`.

## 🚀 Cara Menggunakan

1. **Download** atau clone repo ini:
   ```bash
   git clone https://github.com/USERNAME/NAMA-REPO.git
   ```
2. Buka file `lab_modul_a_v5.html` di browser (Chrome/Firefox/Edge).
3. Pilih node di tab atas terminal, lalu ketik `help` atau `guide` untuk melihat daftar perintah.
4. Kerjakan tugas sesi per sesi — skor akan bertambah otomatis. Selamat berlatih! 💪

> Alternatif: aktifkan **GitHub Pages** di repo ini agar simulator bisa diakses langsung lewat link tanpa download.

## 🗺️ Topologi

```
Internet (ISP 203.0.113.5)
        │
   [eth0 WAN 203.0.113.6/30]
     lnx01 — Gateway/NAT
   [eth1 LAN 192.168.1.1/24]
        │
  ┌─────┼──────────┬─────────────┐
lnx2   lnx2b     dc01          winclt
.11    .12      .20 (AD/DNS)   .50

partner01 ── linclt   (jaringan partner, via static route)
```

## 🎯 Untuk Siapa?

- Siswa **TKJ / SIJA** yang mempersiapkan **LKS ITNS**
- Guru yang butuh media latihan praktik jaringan di kelas
- Siapa pun yang ingin belajar **Linux networking, Active Directory, dan integrasi Linux–Windows** tanpa setup lab fisik

## 📄 Lisensi

Gratis digunakan untuk keperluan belajar dan latihan. Silakan fork, modifikasi, dan bagikan. Jangan lupa ⭐ repo ini kalau bermanfaat!
