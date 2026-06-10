# Template Struktur Dokumentasi AI Agent untuk Project Besar

Template ini digunakan agar AI Agent memahami konteks project dari awal sampai akhir, tetapi tetap bekerja secara bertahap sesuai perintah user.

Tujuan utama struktur ini:

- AI memahami konteks project.
- AI tidak membuat full app sekali jalan.
- AI tidak membuat fitur di luar perintah.
- AI mengikuti aturan bisnis, role, database, UI, security, dan struktur project.
- AI bekerja bertahap berdasarkan instruksi spesifik.

---

## 1. Struktur Folder

```txt
project/
├── AGENTS.md
└── .docs/
    ├── 01-prd.md
    ├── 02-business-rules.md
    ├── 03-roles.md
    ├── 04-sidebar-roles.md
    ├── 05-database.md
    ├── 06-api.md
    ├── 07-ui.md
    ├── 08-validation.md
    ├── 09-security.md
    ├── 10-structure.md
    └── 11-progress.md
```

---

## 2. Konsep Utama

`AGENTS.md` adalah gerbang utama untuk AI.

Folder `.docs/` adalah tempat menyimpan konteks project.

AI harus membaca dokumen sesuai kebutuhan, tetapi tidak boleh langsung membuat seluruh aplikasi hanya karena semua dokumen sudah tersedia.

Cara kerja yang benar:

```txt
Baca konteks → pahami aturan → tunggu perintah user → kerjakan bagian kecil → update progress
```

Cara kerja yang harus dihindari:

```txt
Baca konteks → langsung buat full app lengkap
```

---

# 3. Penjelasan Setiap File

---

## `AGENTS.md`

### Fungsi

File utama yang mengatur perilaku AI Agent.

File ini berisi:

- Dokumen apa saja yang wajib dibaca.
- Urutan prioritas dokumen.
- Aturan agar AI tidak membuat full app sekali jalan.
- Aturan kerja bertahap.
- Larangan utama.

### Isi yang disarankan

```md
# AGENTS.md

## Main Instruction

Folder `.docs/` adalah sumber konteks project.
AI wajib membaca dokumen yang relevan sebelum membuat atau mengubah kode.

## Execution Policy

- Jangan membuat full app sekaligus.
- Jangan membuat full module tanpa perintah eksplisit.
- Jangan membuat fitur di luar instruksi user.
- Kerjakan hanya bagian yang diminta user.
- Jika user meminta analisis, jangan menulis kode.
- Jika user meminta rencana, buat rencana saja.
- Jika user meminta implementasi, implementasikan bagian yang diminta saja.

## Required Reading

Sebelum bekerja, baca dokumen yang relevan:

1. `.docs/01-prd.md`
2. `.docs/02-business-rules.md`
3. `.docs/03-roles.md`
4. `.docs/04-sidebar-roles.md`
5. `.docs/05-database.md`
6. `.docs/06-api.md`
7. `.docs/07-ui.md`
8. `.docs/08-validation.md`
9. `.docs/09-security.md`
10. `.docs/10-structure.md`
11. `.docs/11-progress.md`

## Documentation Priority

Jika ada konflik antar dokumen, ikuti urutan ini:

1. `AGENTS.md`
2. `.docs/01-prd.md`
3. `.docs/02-business-rules.md`
4. `.docs/09-security.md`
5. `.docs/05-database.md`
6. `.docs/03-roles.md`
7. `.docs/04-sidebar-roles.md`
8. `.docs/06-api.md`
9. `.docs/07-ui.md`
10. `.docs/08-validation.md`
11. `.docs/10-structure.md`
12. `.docs/11-progress.md`

## Working Rules

- Baca file terkait sebelum coding.
- Ikuti pola kode yang sudah ada.
- Jangan refactor besar tanpa perintah.
- Jangan menambah package baru tanpa alasan kuat.
- Jangan menghapus fitur lama tanpa instruksi eksplisit.
- Jelaskan file yang dibuat atau diubah setelah selesai.

## Forbidden Actions

AI dilarang:

- Membuat aplikasi lengkap sekali jalan.
- Membuat semua CRUD sekaligus tanpa perintah.
- Membuat database lengkap tanpa instruksi bertahap.
- Membuat fitur di luar PRD.
- Mengubah role, permission, atau struktur database tanpa instruksi jelas.
- Menyimpan secret, token, API key, atau password di source code.
```

---

## `.docs/01-prd.md`

### Fungsi

Dokumen utama yang menjelaskan tujuan project.

PRD membantu AI memahami:

- Project ini apa.
- Siapa user-nya.
- Masalah apa yang diselesaikan.
- Fitur utama apa saja.
- Fitur apa yang tidak termasuk scope.

### Isi singkat yang bisa ditulis

```md
# PRD

## Project Name
Nama project.

## Project Goal
Tujuan utama project.

## Target Users
Daftar target pengguna.

## Core Features
Fitur utama yang akan dibuat.

## Out of Scope
Fitur yang tidak dibuat untuk tahap awal.

## Success Criteria
Syarat project dianggap berhasil.
```

### Contoh singkat

```md
Project ini adalah SaaS dashboard untuk manajemen data internal.
Fitur utama: login, dashboard multi-role, CRUD data utama, laporan.
Tidak termasuk tahap awal: mobile app, payment gateway, dan integrasi pihak ketiga.
```

---

## `.docs/02-business-rules.md`

### Fungsi

Berisi aturan bisnis atau aturan logic sistem.

File ini membuat AI tidak asal membuat alur sistem.

### Isi singkat yang bisa ditulis

```md
# Business Rules

## User Rules
Aturan user.

## Data Rules
Aturan data.

## Approval Rules
Aturan approval jika ada.

## Report Rules
Aturan laporan.

## Forbidden Logic
Hal yang tidak boleh dilakukan sistem.
```

### Contoh singkat

```md
- User inactive tidak boleh login.
- Admin tidak boleh menghapus Super Admin.
- Data yang sudah approved tidak boleh diedit user biasa.
- Data penting harus menggunakan soft delete.
```

---

## `.docs/03-roles.md`

### Fungsi

Berisi daftar role dan tanggung jawab setiap role.

File ini membantu AI memahami siapa yang boleh melakukan apa.

### Isi singkat yang bisa ditulis

```md
# Roles

## Super Admin
Tugas dan hak akses Super Admin.

## Admin
Tugas dan hak akses Admin.

## Staff
Tugas dan hak akses Staff.

## User
Tugas dan hak akses User.
```

### Contoh singkat

```md
- Super Admin: akses penuh ke semua fitur.
- Admin: mengelola data operasional.
- Staff: input dan update data tertentu.
- User: melihat dan mengelola data miliknya sendiri.
```

---

## `.docs/04-sidebar-roles.md`

### Fungsi

Berisi menu sidebar untuk setiap role.

File ini mencegah AI membuat menu dashboard sembarangan.

### Isi singkat yang bisa ditulis

```md
# Sidebar by Roles

## Super Admin Sidebar
Daftar menu Super Admin.

## Admin Sidebar
Daftar menu Admin.

## Staff Sidebar
Daftar menu Staff.

## User Sidebar
Daftar menu User.
```

### Contoh singkat

```md
Super Admin:
- Dashboard
- Users
- Roles
- Reports
- Settings

Admin:
- Dashboard
- Data Management
- Reports

User:
- Dashboard
- My Data
- Profile
```

---

## `.docs/05-database.md`

### Fungsi

Berisi aturan database.

File ini membantu AI konsisten saat membuat tabel, kolom, relasi, migration, dan index.

### Isi singkat yang bisa ditulis

```md
# Database

## Database Engine
Database yang digunakan.

## Naming Convention
Aturan nama tabel dan kolom.

## Migration Rules
Aturan migration.

## Relationship Rules
Aturan relasi.

## Index Rules
Aturan index.
```

### Contoh singkat

```md
- Nama tabel menggunakan plural: users, roles, products.
- Foreign key menggunakan format user_id, role_id.
- Kolom yang sering difilter wajib diberi index.
- Data penting menggunakan soft delete.
- Jangan mengubah migration lama jika project sudah production.
```

---

## `.docs/06-api.md`

### Fungsi

Berisi standar API.

File ini membuat endpoint dan response API konsisten.

### Isi singkat yang bisa ditulis

```md
# API

## API Rules
Aturan umum API.

## Endpoint Convention
Aturan penamaan endpoint.

## Response Format
Format response sukses dan error.

## Auth Rules
Aturan authentication dan authorization API.
```

### Contoh singkat

```md
Response sukses:
{
  "success": true,
  "message": "Berhasil",
  "data": {}
}

Response error:
{
  "success": false,
  "message": "Terjadi kesalahan",
  "errors": {}
}
```

---

## `.docs/07-ui.md`

### Fungsi

Berisi aturan tampilan dan teknologi UI.

File ini membantu AI membuat tampilan yang konsisten, modern, dan profesional.

### Isi singkat yang bisa ditulis

```md
# UI Guidelines

## Design Goal
Arah desain project.

## UI Stack
Library dan teknologi UI.

## Layout Rules
Aturan layout dashboard.

## Component Rules
Aturan komponen.

## Theme Rules
Aturan dark mode/light mode.
```

### Contoh singkat

```md
- Gunakan Tailwind CSS.
- Dashboard wajib memiliki sidebar, topbar, footer, dan breadcrumb.
- Gunakan SweetAlert2 untuk notifikasi dan konfirmasi.
- Gunakan icon modern seperti Lucide atau Heroicons.
- Tampilan harus responsive dan clean seperti SaaS modern.
```

---

## `.docs/08-validation.md`

### Fungsi

Berisi aturan validasi form dan pesan error.

File ini membuat validasi frontend dan backend lebih konsisten.

### Isi singkat yang bisa ditulis

```md
# Validation

## General Rules
Aturan umum validasi.

## Language Rules
Bahasa pesan validasi.

## Common Validation Messages
Pesan validasi umum.

## Frontend Validation
Aturan validasi frontend.

## Backend Validation
Aturan validasi backend.
```

### Contoh singkat

```md
- Semua pesan validasi menggunakan Bahasa Indonesia.
- Validasi backend tetap wajib meskipun frontend sudah validasi.
- Email harus valid dan unik.
- Password minimal 8 karakter.
- Field wajib diberi pesan: "Nama field wajib diisi."
```

---

## `.docs/09-security.md`

### Fungsi

Berisi aturan keamanan project.

File ini penting agar AI tidak hanya fokus membuat fitur, tetapi juga menjaga keamanan.

### Isi singkat yang bisa ditulis

```md
# Security

## Authentication
Aturan login dan password.

## Authorization
Aturan role dan permission.

## Data Protection
Aturan perlindungan data.

## Secret Management
Aturan API key dan environment.

## Common Security Risks
Risiko yang harus dihindari.
```

### Contoh singkat

```md
- Password wajib di-hash.
- Jangan hardcode API key, token, password, atau secret.
- Role check wajib dilakukan di backend.
- Jangan hanya menyembunyikan menu di frontend.
- Jangan expose stack trace ke user.
- Semua input user wajib divalidasi.
```

---

## `.docs/10-structure.md`

### Fungsi

Berisi aturan struktur folder, file, dan pola kode.

File ini membantu project tetap rapi dan mudah dirawat.

### Isi singkat yang bisa ditulis

```md
# Project Structure

## Folder Rules
Aturan folder.

## File Naming Rules
Aturan nama file.

## Code Organization
Aturan pemisahan logic.

## Best Practice
Praktik terbaik yang wajib diikuti.
```

### Contoh singkat

```md
- Controller tidak boleh terlalu gemuk.
- Business logic diletakkan di service layer.
- Komponen UI reusable diletakkan di folder components.
- Helper umum diletakkan di folder utils atau helpers.
- Ikuti struktur folder yang sudah ada.
- Jangan membuat file duplikat jika fungsi sudah tersedia.
```

---

## `.docs/11-progress.md`

### Fungsi

Berisi catatan progress project.

File ini berguna agar AI tahu pekerjaan apa yang sudah selesai, sedang dikerjakan, dan belum dikerjakan.

File ini sangat penting untuk kerja bertahap.

### Isi singkat yang bisa ditulis

```md
# Project Progress

## Completed
Daftar fitur yang sudah selesai.

## In Progress
Daftar fitur yang sedang dikerjakan.

## Pending
Daftar fitur yang belum dikerjakan.

## Notes
Catatan penting untuk sesi berikutnya.
```

### Contoh singkat

```md
## Completed
- Setup project
- Login page
- Auth backend

## In Progress
- Dashboard Super Admin

## Pending
- CRUD Users
- Reports
- Export Excel

## Notes
Jangan lanjut ke CRUD Users sebelum dashboard Super Admin selesai dicek.
```

---

# 4. Urutan Baca yang Disarankan untuk AI

Saat AI diminta memahami project, urutan baca yang ideal adalah:

```txt
1. AGENTS.md
2. .docs/01-prd.md
3. .docs/02-business-rules.md
4. .docs/03-roles.md
5. .docs/04-sidebar-roles.md
6. .docs/05-database.md
7. .docs/06-api.md
8. .docs/07-ui.md
9. .docs/08-validation.md
10. .docs/09-security.md
11. .docs/10-structure.md
12. .docs/11-progress.md
```

Namun saat mengerjakan task tertentu, AI cukup membaca dokumen yang relevan.

Contoh:

```txt
Task: Buat halaman login
Baca:
- AGENTS.md
- 01-prd.md
- 07-ui.md
- 08-validation.md
- 09-security.md
- 10-structure.md
- 11-progress.md
```

```txt
Task: Buat tabel users dan roles
Baca:
- AGENTS.md
- 02-business-rules.md
- 03-roles.md
- 05-database.md
- 09-security.md
- 10-structure.md
- 11-progress.md
```

---

# 5. Prinsip Agar AI Tidak Ngawur

Gunakan prinsip ini di semua project:

```txt
Konteks lengkap, eksekusi kecil.
```

Artinya:

- Dokumentasi boleh lengkap.
- Tapi implementasi harus bertahap.
- AI tidak boleh membuat semua fitur sekaligus.
- AI hanya mengerjakan instruksi terakhir dari user.

---

# 6. Pola Perintah yang Disarankan ke AI

Gunakan perintah seperti ini:

```txt
Baca AGENTS.md dan dokumen terkait. Jangan coding dulu. Berikan ringkasan pemahamanmu.
```

```txt
Buat rencana implementasi fitur login berdasarkan dokumen. Jangan coding dulu.
```

```txt
Lanjut implementasi backend login saja. Jangan buat dashboard dulu.
```

```txt
Sekarang buat UI login saja sesuai ui.md dan validation.md.
```

```txt
Update 11-progress.md setelah fitur ini selesai.
```

Perintah seperti ini akan membuat AI bekerja lebih terkendali.

---

# 7. Kesimpulan

Struktur ini sudah cukup kuat untuk project besar:

```txt
project/
├── AGENTS.md
└── .docs/
    ├── 01-prd.md
    ├── 02-business-rules.md
    ├── 03-roles.md
    ├── 04-sidebar-roles.md
    ├── 05-database.md
    ├── 06-api.md
    ├── 07-ui.md
    ├── 08-validation.md
    ├── 09-security.md
    ├── 10-structure.md
    └── 11-progress.md
```

Peran utamanya:

```txt
AGENTS.md           = aturan kerja AI
01-prd.md           = tujuan dan scope project
02-business-rules.md = aturan bisnis
03-roles.md         = daftar role dan tugas
04-sidebar-roles.md = menu tiap role
05-database.md      = aturan database
06-api.md           = aturan API
07-ui.md            = aturan tampilan
08-validation.md    = aturan validasi
09-security.md      = aturan keamanan
10-structure.md     = aturan struktur kode
11-progress.md      = catatan progress bertahap

