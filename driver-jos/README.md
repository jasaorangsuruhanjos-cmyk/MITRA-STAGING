# JOS Driver — Staging

Aplikasi Driver JOS dibuat terpisah dari aplikasi pelanggan dan Portal Mitra produksi.

## Status saat ini
- UI aplikasi dan navigasi dasar tersedia.
- Login email/password dan registrasi Driver terhubung ke proyek Supabase staging khusus.
- Registrasi menyimpan profil, nomor WhatsApp, jenis kendaraan, dan nomor polisi.
- Status akun dan kendaraan otomatis berawal dari `pending`; Driver belum bisa menerima order.
- RLS aktif pada tabel profil, kendaraan, dan dokumen Driver.
- Belum ada integrasi order produksi, GPS, pembayaran, pendapatan, atau notifikasi.
- Tidak ada koneksi ke database produksi JOS atau Rush Hour.

## Backend staging
- Supabase project: `JOS-DRIVER-STAGING`
- Project ref: `szuerkvchapsciccpeyp`
- Region: `ap-southeast-1`
- URL: `https://szuerkvchapsciccpeyp.supabase.co`
- Frontend hanya menggunakan publishable key. Jangan pernah memasukkan service-role/secret key ke file frontend.

## Tahap berikutnya
1. Uji pendaftaran dan verifikasi email dari browser.
2. Siapkan proses persetujuan admin yang aman (hanya admin berwenang yang dapat mengubah status).
3. Siapkan upload dokumen ke bucket privat dengan aturan akses per Driver.
4. Setelah alur verifikasi lolos, rancang order kendaraan dan status perjalanan di staging.

## Jenis kendaraan
Pickup, Blind Van, Engkel, dan Truk.

## URL aplikasi
https://jasaorangsuruhanjos-cmyk.github.io/MITRA-STAGING/driver-jos/
