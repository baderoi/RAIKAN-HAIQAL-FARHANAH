# HAIQAL & FARHANAH — Raikan Bersama

Laman buku tetamu digital dengan reka bentuk minimal, elegan dan responsif.

## Fail
- `index.html` — laman utama dan asas buku tetamu.

## Pengaktifan GitHub Pages
1. Buka **Settings** repositori.
2. Pilih **Pages** pada menu kiri.
3. Di bawah **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch **main** dan folder **/(root)**.
5. Klik **Save**. Tunggu proses penerbitan selesai.

Alamat laman:
https://baderoi.github.io/RAIKAN-HAIQAL-FARHANAH/

## Sambungan Supabase
Laman ini masih memerlukan konfigurasi Supabase sebelum borang ucapan boleh digunakan:
- Cipta jadual `messages` dengan lajur `id`, `guest_name`, `message`, `created_at`.
- Aktifkan Row Level Security (RLS).
- Benarkan tetamu membaca ucapan dan memasukkan ucapan melalui polisi RLS yang sesuai.
- Masukkan Project URL dan anon/publishable key ke dalam bahagian konfigurasi `index.html`.

Jangan sekali-kali letakkan Supabase `service_role` key atau Cloudinary API secret di dalam fail frontend.

## Galeri dan akses pemilik
Galeri Cloudinary, log masuk pemilik, muat naik dan pemadaman imej belum diaktifkan. Fungsi ini perlu disambungkan melalui Supabase Auth, RLS dan Supabase Edge Functions yang menyimpan rahsia Cloudinary di bahagian pelayan.
