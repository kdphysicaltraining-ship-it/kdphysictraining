# Ksatriya Digdaya — Performance Tracker

Aplikasi pelacak performa peserta bimbel (peserta, input hasil tes, analisis, rapor PDF, jadwal latihan, standar penilaian). Satu file statis `index.html`, tanpa server.

## Menjalankan
Buka `index.html` di peramban, atau deploy ke GitHub Pages (workflow sudah disertakan: *Settings → Pages → Source: GitHub Actions*, lalu push ke `main`).

## Mode online (data dibagikan via Supabase)
1. Buat proyek di [supabase.com](https://supabase.com) (gratis).
2. **SQL Editor** → jalankan isi `supabase/schema.sql`.
3. **Authentication → Providers → Email**: matikan *Allow new users to sign up* (penting, supaya orang luar tidak bisa mendaftar).
4. **Authentication → Users → Add user**: buat akun Anda (centang auto-confirm).
5. Isi `supabaseUrl` dan `supabaseKey` (anon/publishable) di `config.js`, commit, push.
6. Login pertama dengan akun Supabase tadi: email itu otomatis menjadi **admin** dan data awal kosong dibuat di server.
7. Tambah pelatih: di app *Pengaturan → Manajemen Akun* (peran Pelatih), **lalu** buat pengguna dengan email yang sama di Supabase Users.

Cara kerja: seluruh data disimpan sebagai satu dokumen JSON di tabel `app_state`; perubahan tersimpan otomatis, dan app mengecek pembaruan tiap 20 detik. Bila dua orang mengedit bersamaan, yang terlambat menyimpan akan diberi tahu dan data terbaru dimuat (perubahannya tidak tersimpan).

Batasan mode online:
- Hanya **admin dan pelatih** yang bisa login online. Login peserta tidak didukung, karena RLS berlaku per dokumen: peserta yang bisa membaca akan bisa membaca data semua peserta lewat API.
- Pelatih secara teknis bisa mengubah seluruh dokumen (pembatasan peran hanya di tampilan). Beri akun hanya ke orang tepercaya.
- Impor cadangan menimpa semua data; pastikan email Anda ada di daftar akun cadangan, atau Anda terkunci keluar.
- Kosongkan `config.js` untuk kembali ke mode lokal (data di peramban, login `admin@ksatriya.local` / `GantiSandi123`, ganti segera).

## Mengedit tes secara manual
Menu **Standar** (khusus admin):
- **Jenis Tes**: tambah, ubah, hapus tes (nama, satuan, arah nilai, komponen, kelompok, opsional, desimal). Daftar awal berisi tes umum dan bebas Anda ubah.
- **Tabel Standar**: isi tabel konversi `nilai_mentah,skor` per tes/target/jenis kelamin/usia/tahun. Tidak ada standar resmi bawaan; tes tanpa standar tampil sebagai "Standar belum dikonfigurasi".

## Data & keamanan (penting)
- Mode lokal: data di `localStorage` peramban (kunci `ksatriya.db.v1`), tidak tersinkron antar perangkat.
- Gunakan *Pengaturan → Data Aplikasi → Ekspor cadangan (JSON)* secara berkala; *Impor cadangan* untuk memulihkan.
- Mode lokal: login hanya pembatas tampilan di sisi klien. Mode online memakai Supabase Auth (kata sandi tidak disimpan di data aplikasi).
- Jangan commit file cadangan JSON berisi data peserta ke repo publik.

## Catatan teknis
Repo ini berisi hasil build (Vite + React, sudah diminify), bukan source asli. Perubahan dari versi demo: data simulasi dan akun demo dihapus, seed awal kosong (hanya 1 admin), kunci storage diganti, label "simulasi/demo" dihapus, akun peserta otomatis memakai kata sandi acak, serta ditambah ekspor/impor cadangan. Bila Anda masih punya source Vite aslinya, sebaiknya commit source itu dan terapkan perubahan yang sama di sana.
