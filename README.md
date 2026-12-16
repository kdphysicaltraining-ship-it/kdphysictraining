# Ksatriya Digdaya — Performance Tracker

Aplikasi pelacak performa peserta bimbel (peserta, input hasil tes, analisis, rapor PDF, jadwal latihan, standar penilaian). Satu file statis `index.html`, tanpa server.

## Menjalankan
Buka `index.html` di peramban, atau deploy ke GitHub Pages (workflow sudah disertakan: *Settings → Pages → Source: GitHub Actions*, lalu push ke `main`).

## Login pertama
- Email: `admin@ksatriya.local`
- Kata sandi: `GantiSandi123`

**Segera ganti** di menu *Pengaturan → Ganti Kata Sandi* (min. 8 karakter). Tambah akun pelatih/admin di *Pengaturan → Manajemen Akun*.

## Mengedit tes secara manual
Menu **Standar** (khusus admin):
- **Jenis Tes**: tambah, ubah, hapus tes (nama, satuan, arah nilai, komponen, kelompok, opsional, desimal). Daftar awal berisi tes umum dan bebas Anda ubah.
- **Tabel Standar**: isi tabel konversi `nilai_mentah,skor` per tes/target/jenis kelamin/usia/tahun. Tidak ada standar resmi bawaan; tes tanpa standar tampil sebagai "Standar belum dikonfigurasi".

## Data & keamanan (penting)
- Semua data disimpan di `localStorage` peramban (kunci `ksatriya.db.v1`), **bukan** di server. Data tidak otomatis tersinkron antar perangkat.
- Gunakan *Pengaturan → Data Aplikasi → Ekspor cadangan (JSON)* secara berkala; *Impor cadangan* untuk memulihkan.
- Login hanya pembatas tampilan di sisi klien (kata sandi disimpan apa adanya di localStorage). Jangan dipakai untuk data sensitif yang butuh keamanan nyata; untuk itu perlu backend dengan autentikasi sungguhan.
- Jangan commit file cadangan JSON berisi data peserta ke repo publik.

## Catatan teknis
Repo ini berisi hasil build (Vite + React, sudah diminify), bukan source asli. Perubahan dari versi demo: data simulasi dan akun demo dihapus, seed awal kosong (hanya 1 admin), kunci storage diganti, label "simulasi/demo" dihapus, akun peserta otomatis memakai kata sandi acak, serta ditambah ekspor/impor cadangan. Bila Anda masih punya source Vite aslinya, sebaiknya commit source itu dan terapkan perubahan yang sama di sana.
