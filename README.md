# Ksatriya Digdaya — Performance Tracker

Sistem pemantauan perkembangan fisik peserta Bina Jasmani (calon TNI, POLRI, Akmil, Akpol, sekolah kedinasan).
React + TypeScript + Tailwind + Recharts di frontend; **Supabase** (PostgreSQL, Auth, Realtime, Row Level Security) di backend.
Tidak ada data contoh. Semua data berasal dari database Anda.

## Pasang (±15 menit)

1. **Buat proyek Supabase** di supabase.com.
2. **Database:** buka *SQL Editor*, tempel seluruh isi `supabase/schema.sql`, jalankan. (Aman dijalankan ulang.)
3. **Matikan pendaftaran publik:** *Authentication → Providers → Email → matikan "Allow new users to sign up"*.
4. **Buat admin pertama:** *Authentication → Users → Add user* (centang auto-confirm). Pengguna pertama otomatis menjadi **admin**.
5. **Edge Function manajemen akun** (untuk membuat akun pelatih/peserta dari aplikasi):
   ```
   npm i -g supabase
   supabase login
   supabase link --project-ref <ref-proyek>
   supabase functions deploy admin-users
   ```
   Kunci `service_role` dipakai otomatis di server oleh Supabase; **jangan pernah** menaruhnya di frontend.
6. **Hubungkan frontend:** isi `public/config.js` (atau `.env` → `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`) dengan *Project URL* dan *anon key* dari *Project Settings → API*.
7. **Build & hosting:**
   ```
   npm install
   npm run build        # hasil di dist/
   ```
   Unggah `dist/` ke Vercel/Netlify/hosting statis lain (tidak bisa dibuka dengan klik ganda dari folder; harus dilayani lewat HTTP). Pada build yang sudah jadi, `config.js` di dalam `dist/` bisa diedit langsung.
8. Masuk sebagai admin → *Pengaturan Akun* → buat pelatih → *Data Peserta* → tambah peserta → buat akun login peserta.

## Alur kerja

- **Jenis Tes** (admin & pelatih): bentuk tes sendiri — nama, tipe isian (angka atau waktu `menit:detik`), satuan, arah penilaian (besar/kecil lebih baik), komponen kemampuan, rentang wajar untuk validasi, kolom keterangan tambahan (mis. gaya renang), petunjuk, aktif/nonaktif. Tes bisa ditambah langsung dari halaman *Input Hasil Tes*.
- **Standar Penilaian** (admin): isi tabel konversi dari pedoman resmi, per instansi/jenis kelamin/usia/tahun/tanggal berlaku. **Sistem tidak menyediakan angka standar resmi.** Tanpa standar yang cocok, hasil tampil sebagai nilai mentah dengan status “Standar belum dikonfigurasi”.
- **Skor dihitung di database** (trigger), bukan di peramban. Skor disimpan bersama standar yang dipakai, sehingga **merevisi standar tidak mengubah skor lama**. Admin dapat memilih *Hitung ulang* bila memang ingin menerapkan standar baru ke hasil lama.
- Riwayat tes tidak pernah ditimpa: setiap input membuat sesi tes baru.

## Keamanan

- Hak akses ditegakkan di database (RLS), bukan hanya di tampilan: peserta hanya melihat datanya sendiri, pelatih hanya peserta binaannya, NIK hanya admin, standar hanya diubah admin, peserta tidak dapat mengubah nilai.
- Peran disimpan di tabel `profiles` dan hanya dapat diubah admin.
- Pembuatan/penghapusan akun lewat Edge Function yang memeriksa bahwa pemanggil adalah admin.
- **Backup:** aktifkan backup harian di Supabase (paket Pro) atau jalankan `pg_dump` terjadwal. Lihat *Database → Backups*.

## Pengujian

```
npm install
npm run test:db     # 85 pemeriksaan skema + RLS pada Postgres lokal (PGlite)
```
Cakupan: akses per peran, penolakan eskalasi peran, NIK, standar berversi dan tanggal berlaku, skor server (termasuk arah waktu), jenis tes kustom, kehadiran, evaluasi, log aktivitas, cascade hapus, skema dapat dijalankan ulang.

## Batasan yang perlu diketahui

- **Belum diuji pada proyek Supabase sungguhan.** Skema/RLS diuji di Postgres lokal; antarmuka diuji end-to-end terhadap Postgres lokal itu. Yang belum teruji: Edge Function `admin-users`, Realtime sungguhan, dan Auth Supabase. Uji langkah 1–8 di proyek staging sebelum dipakai untuk data sebenarnya.
- Aplikasi memuat seluruh data yang boleh dilihat pengguna sekaligus. Cocok untuk ratusan peserta; untuk skala lebih besar perlu paginasi per halaman.
- Foto peserta disimpan (diperkecil ±360 px) di kolom database, bukan Supabase Storage.
- Lupa kata sandi: admin mengatur ulang dari *Pengaturan Akun* (belum ada tautan reset lewat email).
- Notifikasi dalam aplikasi dan pengelompokan peserta (tabel `notifications`, `groups`) sudah ada di skema tetapi belum punya antarmuka.
- Estimasi VO₂max dari tes Cooper memakai rumus (jarak − 504,9) / 44,73 dan hanya bersifat estimasi.
