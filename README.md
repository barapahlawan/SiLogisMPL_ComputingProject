<div align="center">
  <img src="./Logo_MPL.jpeg" alt="Logo CV. Mandiri Perkasa Logis" width="220" />
  <h1>SiLogisMPL</h1>
  <p><strong>Sistem Informasi Logistik CV. Mandiri Perkasa Logis</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Frontend-React.js-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React.js" />
    <img src="https://img.shields.io/badge/Styling-Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Backend-Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot" />
    <img src="https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
    <img src="https://img.shields.io/badge/Database-MySQL%20%7C%20PostgreSQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="Database" />
    <img src="https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  </p>

  <p>
    <a href="https://silogismpl-user.vercel.app/">🌐 Live Demo (Customer)</a> •
    <a href="https://silogismpl-admin.vercel.app/">🛠️ Live Demo (Admin)</a> •
    <a href="https://www.figma.com/design/Yzvp3EUCbC6sKT3X1HlVdD/CV-MANDIRI-PERKASA?node-id=1918-3601&t=xoKFKqxRXgvg8HHj-1">🎨 UI Design (Figma)</a>
  </p>
</div>

---

## 📖 Tentang Proyek

**SiLogisMPL** adalah platform layanan logistik berbasis web yang dirancang untuk mendigitalisasi proses operasional **CV. Mandiri Perkasa Logis**, mulai dari pemesanan jasa pengantaran barang secara mandiri, verifikasi pesanan, penerbitan *invoice* digital, hingga pemantauan status pengiriman secara transparan.

Sebelumnya, proses operasional dilakukan secara konvensional (telepon/kunjungan langsung) sehingga rawan kesalahan pencatatan dan sulit dipantau oleh pelanggan. SiLogisMPL hadir sebagai solusi terintegrasi yang menghubungkan **Customer** dan **Admin** dalam satu platform dengan sistem keamanan **Role-Based Access Control (RBAC)**.

> Proyek ini dikembangkan oleh **Kelompok 15 (IF-47-GABUP.04)** dalam rangka mata kuliah *Computing Project*, Program Studi S-1 Informatika, Fakultas Informatika, **Universitas Telkom** (2026).

---

## ✨ Fitur Utama

### 👤 Modul Customer (Pelanggan)
- **Registrasi & Login:** Autentikasi akun pelanggan dengan validasi email dan kata sandi.
- **Company Profile & Layanan:** Informasi resmi perusahaan, visi & misi, nilai perusahaan, layanan unggulan, serta pilihan armada (**Pickup**, **Truck**, **Fuso**).
- **Form Pemesanan Multi-Langkah:** Pengajuan pengiriman mandiri (*Detail Barang → Informasi Pengiriman → Pilih Armada → Ringkasan & Konfirmasi*).
- **Upload Bukti Pembayaran:** Mengunggah bukti transfer untuk diverifikasi secara manual oleh Admin.
- **Pemantauan Status Pengiriman:** Melacak tahapan pengiriman (*Verifikasi → Pengantaran → Selesai*) lengkap dengan informasi *driver* dan plat nomor kendaraan.
- **Riwayat Pesanan & Download Invoice:** Melihat rekam jejak transaksi selesai dan mengunduh *invoice* digital (PDF/PNG/JPG).
- **Ulasan & Rating:** Memberikan rating bintang (1–5) dan ulasan layanan setelah pesanan selesai.
- **Integrasi WhatsApp:** Akses komunikasi langsung dengan pihak perusahaan.

### 🛠️ Modul Admin (Pengelola Sistem)
- **Login Admin (Protected Route):** Akses khusus panel administrasi yang terpisah dari akun pelanggan.
- **Dashboard & Manajemen Pesanan:** Memantau pesanan masuk, meninjau detail, menugaskan *driver* serta plat nomor, dan memverifikasi pesanan.
- **Verifikasi Pembayaran & Upload Invoice:** Memvalidasi bukti transfer secara manual dan mengunggah dokumen *invoice* digital ke *Cloud Storage*.
- **Manajemen Status Pengiriman:** Memperbarui tahapan pengiriman secara berkala (*Diproses → Barang Diambil → Dalam Perjalanan → Tiba di Tujuan*).
- **Manajemen Ulasan:** Membalas atau menghapus ulasan pelanggan untuk menjaga kualitas konten publik.
- **Edit Company Profile & Profil Admin:** Memperbarui konten halaman publik (*Hero, Siapa Kami, Visi & Misi, Nilai, Layanan, Kendaraan*) serta informasi akun admin.

---

## 🏗️ Arsitektur & Teknologi

| Lapisan | Teknologi |
| :--- | :--- |
| **Front-end** | React.js, Tailwind CSS |
| **Back-end** | Java, Spring Boot (RESTful API, JSON, JWT Authentication) |
| **Database** | MySQL (Arsitektur) & PostgreSQL (Lingkungan Pengujian UAT) |
| **Cloud Storage** | Google Drive API (penyimpanan *invoice*, bukti transfer, dan aset gambar) |
| **Komunikasi** | WhatsApp Direct Link API |
| **Hosting (UAT)** | Vercel |

---

## 🌐 Tautan Aplikasi (UAT Environment)

| Role | URL |
| :--- | :--- |
| **Customer / Publik** | [https://silogismpl-user.vercel.app/](https://silogismpl-user.vercel.app/) |
| **Admin Panel** | [https://silogismpl-admin.vercel.app/](https://silogismpl-admin.vercel.app/) |

*Catatan: Tautan di atas merupakan lingkungan pengujian (UAT). Pada tahap produksi (Go Live), tautan akan disesuaikan dengan domain resmi perusahaan.*

---

## 💻 Kebutuhan Perangkat

| Komponen | Minimum | Rekomendasi |
| :--- | :--- | :--- |
| **Hardware** | Komputer/laptop/smartphone dengan koneksi internet stabil | RAM 4 GB atau lebih |
| **Sistem Operasi** | Windows 7, Android 8.0, iOS 13.4 | Windows 10/11, Android terbaru, iOS terbaru |
| **Browser** | Browser bawaan perangkat | Google Chrome, Mozilla Firefox, Microsoft Edge, Safari |

---

## 🚀 Rencana Pengembangan Lanjutan (Roadmap)

- [ ] Integrasi *Payment Gateway* otomatis.
- [ ] Notifikasi otomatis *real-time* melalui Email atau WhatsApp API.
- [ ] Pelacakan lokasi armada berbasis GPS (*live tracking*).
- [ ] Pengembangan arsitektur *multi-tenant* (SaaS) dan laporan rekap transaksi Admin.

---

## 👥 Tim Pengembang (Kelompok 15)

| No | Nama Lengkap | NIM | Peran |
| :-: | :--- | :--- | :--- |
| 1 | Muhammad Akbar Putra Pahlawan | 103012330227 | Project Manager & Business/System Analyst |
| 2 | Zuhri Pratisto Basuki | 103012300249 | UI/UX Designer |
| 3 | Redemtus De Ferento Raka Riesta Resi Ruandhana | 103012300291 | Back-end Developer |
| 4 | Rosalina Siagian | 103012300324 | Front-end Developer & QA Engineer |
| 5 | Nabilah Putri Desky | 103012300343 | UI/UX Support & Software Tester |
| 6 | Gloriana Valdrina Sanampe | 103012300396 | System Analyst |
| 7 | Alexandra Yohana Daris Naibaho | 103012330136 | UI/UX Designer |

- **Dosen Pembimbing:** Prazna Paramitha Avi, S.Kom., M.T. (NIP: 26010023)
- **Mitra / Pemilik Perusahaan:** Dichsan Stillman Sanampe (CV. Mandiri Perkasa Logis)

---

## 📂 Struktur Repositori

```text
SiLogisMPL_ComputingProject/
├── SiLogisMPL_Backend/          # Back-end (Java Spring Boot)
├── SiLogisMPL_Frontend_User/    # Front-end Customer (React.js + Tailwind CSS)
└── SiLogisMPL_Frontend_Admin/   # Front-end Admin (React.js + Tailwind CSS)
