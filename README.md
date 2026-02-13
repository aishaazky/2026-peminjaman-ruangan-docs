# Dokumentasi Sistem Peminjaman Ruangan PENS

Dokumen ini berisi rangkuman perancangan dan refleksi dari PBL Sistem Peminjaman Ruangan.

## 1. Studi Kasus

Latar Belakang Pencatatan peminjaman ruangan oleh Admin Tata Usaha (TU) sebelumnya sering kali mengalami tumpang tindih jadwal dan kesulitan dalam pelacakan status permohonan.
Solusi Mengembangkan sebuah sistem informasi berbasis web yang mendigitalisasi proses sewa, memungkinkan Admin TU untuk mengelola data master ruangan, menginput peminjaman, dan memperbarui status (Pending, Approved, Rejected) secara real-time dengan indikator visual yang jelas.

## 2. Arsitektur Sistem

Sistem ini dibangun menggunakan arsitektur Client-Server dengan pemisahan repository yang jelas
Frontend (Client) Menggunakan React.js (Vite) dan TypeScript untuk membangun antarmuka pengguna yang reaktif dan type-safe.
Backend (Server) Menggunakan ASP.NET Core Web API sebagai penyedia layanan RESTful yang memproses logika bisnis dan validasi data.
Database Menggunakan SQLite yang diakses melalui ORM Entity Framework Core untuk efisiensi penyimpanan data relasional.

## 3. API Specification

Spesifikasi lengkap dari endpoint backend dapat diakses melalui antarmuka Swagger UI saat aplikasi backend dijalankan (secara default di `httplocalhost5065swagger`).
Fitur utama API meliputi
`GET apiruangan` & `POST apiruangan` Manajemen master data ruangan.
`GET apipeminjaman` & `POST apipeminjaman` Operasional transaksi peminjaman.
`PUT apipeminjaman{id}status` Pembaruan status persetujuan spesifik.

## 4. Refleksi

Pembelajaran Utama
Melalui proyek ini, saya mendapatkan pemahaman mendalam tentang implementasi Git Branching Strategy di dunia profesional (memisahkan branch main, develop, dan feature). Saya juga berhasil mempraktikkan integrasi API antara frontend berbasis komponen (React) dengan backend berbasis objek (C# ASP.NET).
Tantangan & Evaluasi
Tantangan terbesar adalah menangani CORS saat menghubungkan port Frontend dan Backend, serta memahami konsep migration pada Entity Framework. Ke depannya, sistem ini dapat dikembangkan lebih lanjut dengan menambahkan fitur LoginAuthentication dan melengkapinya dengan versi aplikasi Mobile.
