# 🎓 Blueprint: Web SIAKAD Kampus

> Sistem Informasi Akademik (SIAKAD) — Blueprint Lengkap
>
> **Brand Colors:** `#2E3586` · `#FAEE08` · `#E6212B` · `#342C2A`

---

## 1. 🎨 Design System

### Color Palette

| Token | Hex | Peran |
|---|---|---|
| `--color-primary` | `#2E3586` | Navigasi, header, tombol utama |
| `--color-accent` | `#FAEE08` | Highlight, badge, CTA sekunder |
| `--color-danger` | `#E6212B` | Error, notifikasi penting, deadline |
| `--color-dark` | `#342C2A` | Teks utama, footer, sidebar gelap |
| `--color-primary-light` | `#3D46B0` | Hover state tombol primary |
| `--color-bg` | `#F4F5FB` | Background halaman |
| `--color-surface` | `#FFFFFF` | Card, modal, panel |
| `--color-text-muted` | `#6B7280` | Label, placeholder |

### Typography
- **Font Heading:** `Inter` (Google Fonts) — bold, modern
- **Font Body:** `Inter` — reguler/medium
- **Scale:** 12 / 14 / 16 / 18 / 24 / 32 / 48 px

### Spacing & Radius
- **Grid:** 8px base unit
- **Border Radius:** `4px` (input), `8px` (card), `12px` (modal), `999px` (badge/pill)
- **Shadow:** `0 2px 8px rgba(46,53,134,0.12)` (card), `0 8px 32px rgba(46,53,134,0.18)` (modal)

### Component Conventions
- **Tombol Primary:** `bg #2E3586`, teks putih, hover `#3D46B0`
- **Tombol Accent:** `bg #FAEE08`, teks `#342C2A`, hover lighten 10%
- **Badge Danger:** `bg #E6212B`, teks putih, radius pill
- **Sidebar:** `bg #2E3586` (dark), teks putih, active item `bg #FAEE08` teks `#342C2A`

---

## 2. 🏗️ Arsitektur Sistem

```mermaid
graph TD
    subgraph Frontend ["🖥️ Frontend (SvelteKit / Next.js)"]
        A[Landing Page] --> B[Login Portal]
        B --> C{Role Router}
        C --> D[Mahasiswa Dashboard]
        C --> E[Dosen Dashboard]
        C --> F[Admin Dashboard]
        C --> G[Pimpinan Dashboard]
    end

    subgraph Backend ["⚙️ Backend (Node.js / Laravel)"]
        H[REST API / GraphQL]
        I[Auth Service - JWT/OAuth]
        J[Notification Service]
        K[Report Generator - PDF]
    end

    subgraph Database ["🗄️ Database"]
        L[(PostgreSQL - Primary)]
        M[(Redis - Cache/Session)]
    end

    subgraph Storage ["📦 Storage"]
        N[MinIO / S3 - File Upload]
    end

    Frontend --> H
    H --> I
    H --> J
    H --> K
    H --> L
    H --> M
    H --> N
```

### Tech Stack Rekomendasi

| Layer | Pilihan Utama | Alternatif |
|---|---|---|
| Frontend | **SvelteKit** | Next.js (React) |
| Backend | **Laravel 11** | Node.js + Express |
| Database | **PostgreSQL** | MySQL |
| Cache | **Redis** | Memcached |
| Auth | **JWT + Refresh Token** | Laravel Sanctum |
| Storage | **MinIO (self-hosted)** | AWS S3 |
| PDF Report | **Puppeteer / DomPDF** | jsPDF |
| Email | **Nodemailer / SMTP** | SendGrid |
| Deployment | **Docker + Nginx** | VPS + PM2 |

---

## 3. 👤 Role & Hak Akses

| Role | Deskripsi | Akses Utama |
|---|---|---|
| **Mahasiswa** | Peserta didik aktif | KRS, nilai, transkrip, tagihan, jadwal |
| **Dosen** | Pengajar & wali studi | Input nilai, absensi, bimbingan, jadwal |
| **Admin Akademik** | Operator akademik | Kelola MK, jadwal, kurikulum, mahasiswa |
| **Admin Keuangan** | Operator keuangan | Tagihan, pembayaran, laporan |
| **Pimpinan** | Dekan/Rektor | Dashboard analitik, laporan keseluruhan |
| **Superadmin** | IT/Developer | Semua akses + konfigurasi sistem |

---

## 4. 📋 Modul Sistem

### 4.1 Modul Mahasiswa

#### 🗂️ KRS (Kartu Rencana Studi)
- Pemilihan mata kuliah per semester
- Validasi batas SKS (min/max)
- Tampilkan silabus & dosen pengampu
- Status persetujuan DPA (Dosen Pembimbing Akademik)
- Cetak KRS (PDF)

#### 📊 Nilai & Transkrip
- Lihat nilai per semester (UTS, UAS, Tugas, Final)
- Hitung IPK & IPS otomatis
- Transkrip sementara & resmi (PDF + watermark)
- Riwayat akademik lengkap

#### 📅 Jadwal Kuliah
- Tampilan kalender/tabel mingguan
- Filter per hari / ruangan / dosen
- Integrasi notifikasi perubahan jadwal

#### 💳 Keuangan
- Tagihan SPP per semester
- Riwayat pembayaran
- Upload bukti bayar
- Download kuitansi resmi

#### 📝 Absensi
- Lihat rekap kehadiran per MK
- Alert jika presensi < batas minimal (misal 75%)

#### 📄 Surat & Dokumen
- Pengajuan surat keterangan aktif, surat rekomendasi
- Status pengajuan & download dokumen

---

### 4.2 Modul Dosen

#### 📋 Manajemen Kelas
- Lihat daftar MK yang diajar
- Upload materi/silabus per pertemuan
- Absensi mahasiswa (manual / QR Code)

#### 📝 Input Nilai
- Form nilai komponen (tugas, UTS, UAS)
- Kalkulasi nilai akhir otomatis
- Kunci input nilai setelah deadline
- Ekspor nilai ke Excel

#### 🤝 Bimbingan Akademik (DPA)
- Daftar mahasiswa bimbingan
- Persetujuan / penolakan KRS
- Catatan konsultasi & histori

#### 📅 Jadwal Mengajar
- Kalender jadwal dosen
- Input jam pengganti / perubahan jadwal

---

### 4.3 Modul Admin Akademik

#### 🏫 Master Data
- Kelola Fakultas, Program Studi, Jurusan
- Kelola mahasiswa (CRUD + import Excel)
- Kelola dosen & staff

#### 📚 Kurikulum & Mata Kuliah
- CRUD mata kuliah (kode, SKS, prasyarat)
- Mapping kurikulum per angkatan/prodi
- Pengaturan semester aktif

#### 🗓️ Penjadwalan
- Generator jadwal otomatis (tanpa konflik)
- Kelola ruangan & kapasitas
- Distribusi dosen per kelas

#### 🎓 Kelulusan
- Proses wisuda & verifikasi syarat
- Generate ijazah & transkrip resmi

---

### 4.4 Modul Admin Keuangan

- Setup komponen tagihan per mahasiswa
- Konfirmasi pembayaran manual / otomatis (payment gateway)
- Laporan keuangan (harian, bulanan, tahunan)
- Beasiswa & keringanan biaya

---

### 4.5 Modul Pimpinan / Dashboard Analitik

- Total mahasiswa aktif per prodi & angkatan
- Grafik IPK rata-rata per semester
- Persentase kelulusan & DO
- Laporan keuangan ringkas
- Ekspor laporan ke PDF / Excel

---

## 5. 🖼️ Struktur Halaman & UI

### Halaman Publik
```
/ (Landing Page)
├── Header: Logo + Tagline
├── Hero Section: Visual kampus + tombol Login
├── Features Section: Fitur unggulan SIAKAD
├── Statistik: Jumlah mahasiswa, prodi, dosen
└── Footer: Kontak + Alamat kampus
```

### Setelah Login — Layout Utama
```
┌─────────────────────────────────────────────────┐
│  TOPBAR: Logo | Notifikasi | Profil | Logout    │ ← bg #2E3586
├───────────┬─────────────────────────────────────┤
│           │                                     │
│  SIDEBAR  │          MAIN CONTENT               │
│ (bg dark) │        (bg #F4F5FB)                 │
│           │                                     │
│ • Dashboard│  ┌──────┐ ┌──────┐ ┌──────┐       │
│ • KRS     │  │Card  │ │Card  │ │Card  │       │
│ • Nilai   │  └──────┘ └──────┘ └──────┘       │
│ • Jadwal  │                                     │
│ • ...     │  [Tables / Charts / Forms]          │
└───────────┴─────────────────────────────────────┘
```

### Daftar Halaman per Role

#### Mahasiswa
| Path | Halaman |
|---|---|
| `/mahasiswa/dashboard` | Overview: IPK, SKS, tagihan, notif |
| `/mahasiswa/krs` | Pengisian & lihat KRS |
| `/mahasiswa/nilai` | Nilai per semester & IPK |
| `/mahasiswa/transkrip` | Download transkrip |
| `/mahasiswa/jadwal` | Jadwal kuliah mingguan |
| `/mahasiswa/absensi` | Rekap kehadiran |
| `/mahasiswa/keuangan` | Tagihan & riwayat bayar |
| `/mahasiswa/surat` | Pengajuan dokumen |
| `/mahasiswa/profil` | Edit data diri & foto |

#### Dosen
| Path | Halaman |
|---|---|
| `/dosen/dashboard` | Ringkasan kelas & jadwal |
| `/dosen/kelas` | Daftar kelas aktif |
| `/dosen/absensi` | Input absensi mahasiswa |
| `/dosen/nilai` | Input & kelola nilai |
| `/dosen/bimbingan` | Persetujuan KRS + catatan |
| `/dosen/jadwal` | Jadwal mengajar |

#### Admin
| Path | Halaman |
|---|---|
| `/admin/dashboard` | Statistik sistem |
| `/admin/mahasiswa` | Kelola data mahasiswa |
| `/admin/dosen` | Kelola data dosen |
| `/admin/mata-kuliah` | Kelola MK & kurikulum |
| `/admin/jadwal` | Penjadwalan kelas |
| `/admin/ruangan` | Kelola ruang & fasilitas |
| `/admin/semester` | Kelola periode akademik |
| `/admin/laporan` | Generate laporan |
| `/admin/pengumuman` | Buat & kelola pengumuman |

---

## 6. 🗄️ Skema Database (Ringkas)

```mermaid
erDiagram
    USERS ||--o{ MAHASISWA : "profil"
    USERS ||--o{ DOSEN : "profil"
    MAHASISWA ||--o{ KRS : "mengambil"
    MAHASISWA ||--o{ NILAI : "mendapat"
    MAHASISWA ||--o{ TAGIHAN : "memiliki"
    DOSEN ||--o{ KELAS : "mengajar"
    KELAS ||--o{ KRS : "diambil_di"
    KELAS ||--o{ ABSENSI : "memiliki"
    MATA_KULIAH ||--o{ KELAS : "dipecah_jadi"
    PRODI ||--o{ MATA_KULIAH : "memiliki"
    SEMESTER ||--o{ KELAS : "dijadwalkan_di"

    USERS {
        uuid id PK
        string email
        string password_hash
        enum role
        timestamp created_at
    }
    MAHASISWA {
        uuid id PK
        uuid user_id FK
        string nim
        string nama
        uuid prodi_id FK
        int angkatan
        enum status
    }
    MATA_KULIAH {
        uuid id PK
        string kode
        string nama
        int sks
        uuid prasyarat_id FK
    }
    KELAS {
        uuid id PK
        uuid mk_id FK
        uuid dosen_id FK
        uuid semester_id FK
        uuid ruangan_id FK
        string hari
        time jam_mulai
        time jam_selesai
    }
    NILAI {
        uuid id PK
        uuid mahasiswa_id FK
        uuid kelas_id FK
        decimal tugas
        decimal uts
        decimal uas
        decimal nilai_akhir
        string grade
    }
    KRS {
        uuid id PK
        uuid mahasiswa_id FK
        uuid kelas_id FK
        uuid semester_id FK
        enum status
    }
    TAGIHAN {
        uuid id PK
        uuid mahasiswa_id FK
        uuid semester_id FK
        decimal jumlah
        enum status
        date jatuh_tempo
    }
```

---

## 7. 🔔 Sistem Notifikasi

| Trigger | Penerima | Channel |
|---|---|---|
| KRS disetujui/ditolak | Mahasiswa | In-app + Email |
| Nilai final diinput | Mahasiswa | In-app |
| Tagihan jatuh tempo | Mahasiswa | In-app + Email |
| Jadwal berubah | Mahasiswa + Dosen | In-app + Email |
| Absensi < 75% | Mahasiswa + DPA | In-app + Email |
| Pengumuman baru | Semua user | In-app |
| KRS menunggu persetujuan | Dosen DPA | In-app + Email |

---

## 8. 🔐 Keamanan

- **Autentikasi:** JWT (Access Token 15 menit + Refresh Token 7 hari)
- **HTTPS:** SSL/TLS wajib di production
- **Rate Limiting:** Max 60 req/menit per IP
- **Input Validation:** Sanitasi semua form input (XSS/SQL Injection)
- **Role-Based Access Control (RBAC):** Middleware per endpoint
- **Audit Log:** Catat semua aksi sensitif (input nilai, ubah data mahasiswa)
- **2FA Opsional:** TOTP (Google Authenticator) untuk admin & pimpinan

---

## 9. 📁 Struktur Folder Proyek (SvelteKit)

```
my-siakad/
├── src/
│   ├── lib/
│   │   ├── components/        # Komponen reusable
│   │   │   ├── ui/            # Button, Input, Modal, Badge, Table
│   │   │   ├── layout/        # Sidebar, Topbar, Footer
│   │   │   └── charts/        # BarChart, LineChart, PieChart
│   │   ├── stores/            # Svelte stores (auth, notification)
│   │   ├── api/               # Fungsi fetch ke backend
│   │   └── utils/             # Helper functions
│   ├── routes/
│   │   ├── +layout.svelte     # Layout utama (auth check)
│   │   ├── (public)/          # Landing page, login
│   │   ├── mahasiswa/         # Halaman role mahasiswa
│   │   ├── dosen/             # Halaman role dosen
│   │   ├── admin/             # Halaman role admin
│   │   └── pimpinan/          # Halaman dashboard pimpinan
│   └── app.css                # Global CSS + design tokens
├── static/
│   ├── logo.svg
│   └── favicon.ico
├── package.json
└── svelte.config.js
```

---

## 10. 🚀 Roadmap Pengembangan

```mermaid
gantt
    title Roadmap Pengembangan SIAKAD
    dateFormat  YYYY-MM-DD
    section Phase 1 - Fondasi
    Setup project & design system     :done, p1a, 2025-01-01, 14d
    Auth & role management            :done, p1b, after p1a, 14d
    Master data (prodi, MK, dosen)    :done, p1c, after p1b, 10d

    section Phase 2 - Akademik Core
    Modul KRS & persetujuan DPA       :active, p2a, 2025-02-01, 21d
    Modul Nilai & transkrip           :p2b, after p2a, 14d
    Modul Jadwal & penjadwalan        :p2c, after p2b, 14d

    section Phase 3 - Keuangan & Laporan
    Modul tagihan & pembayaran        :p3a, 2025-04-01, 21d
    Modul laporan & export PDF        :p3b, after p3a, 14d
    Dashboard analitik pimpinan       :p3c, after p3b, 10d

    section Phase 4 - Polishing
    Notifikasi real-time              :p4a, 2025-05-15, 14d
    Mobile responsiveness             :p4b, after p4a, 10d
    UAT & bug fixing                  :p4c, after p4b, 14d
    Go-live & training                :milestone, 2025-06-30, 0d
```

---

## 11. ✅ Checklist Persiapan

- [ ] Kumpulkan data kurikulum & struktur akademik kampus
- [ ] Tentukan payment gateway (Midtrans / Xendit / manual)
- [ ] Siapkan server/hosting (min 4 Core CPU, 8GB RAM, 100GB SSD)
- [ ] Daftarkan domain & SSL certificate
- [ ] Desain logo & aset branding final
- [ ] Setup environment: Dev / Staging / Production
- [ ] Buat dokumentasi API (Swagger/Postman)
- [ ] Rencanakan sesi training untuk admin & dosen
- [ ] Buat SOP penggunaan SIAKAD untuk mahasiswa

---

*Blueprint ini dapat dikembangkan lebih lanjut sesuai kebutuhan spesifik kampus.*
