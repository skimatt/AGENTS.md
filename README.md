# AI Agent Project Context Template

Template ini adalah struktur dokumentasi untuk membantu AI Agent memahami konteks project dari awal sampai akhir secara rapi, terarah, dan bertahap.

Tujuan utama repo ini bukan untuk membuat aplikasi langsung secara otomatis, tetapi untuk menjadi **pondasi konteks** agar AI Agent bekerja sesuai instruksi, tidak ngawur, dan tidak membuat fitur di luar perintah.

## Struktur Utama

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

## Konsep Kerja

`AGENTS.md` berfungsi sebagai gerbang utama untuk AI Agent. File ini mengarahkan AI agar membaca dokumen di folder `.docs/` sebagai konteks project.

Folder `.docs/` berisi panduan project seperti tujuan aplikasi, aturan bisnis, role, sidebar, database, API, UI, validasi, keamanan, struktur kode, dan progress pengerjaan.

AI Agent tidak boleh langsung membuat full app setelah membaca dokumentasi. AI hanya boleh bekerja secara bertahap sesuai perintah user.

## Cocok Digunakan Untuk

- Project SaaS
- Dashboard multi-role
- Aplikasi admin panel
- Project Laravel, Next.js, React, Express, atau stack web lainnya
- Project yang ingin dikerjakan bersama AI Agent secara bertahap

## Tujuan Template

- Membuat AI memahami konteks project dengan jelas
- Mengurangi halusinasi dan fitur yang tidak diminta
- Menjaga struktur project tetap rapi
- Membantu kerja bertahap dari planning sampai implementasi
- Menjadi dokumentasi awal untuk project berikutnya

## Cara Pakai

1. Salin struktur ini ke project baru.
2. Isi setiap file di folder `.docs/` sesuai kebutuhan project.
3. Pastikan `AGENTS.md` berisi aturan bahwa AI hanya boleh bekerja sesuai instruksi user.
4. Kerjakan project secara bertahap: setup, auth, role, database, UI, API, testing, lalu deployment.

## Prinsip Utama

> Dokumentasi adalah konteks.  
> Instruksi user adalah perintah eksekusi.  
> AI Agent harus memahami dulu, lalu bekerja bertahap.

## Lisensi

Gunakan, ubah, dan kembangkan template ini sesuai kebutuhan project kamu.
