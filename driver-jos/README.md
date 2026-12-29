# JOS Driver — Staging

Aplikasi Driver JOS dibuat terpisah dari aplikasi pelanggan dan Portal Mitra produksi.

## Status saat ini
- UI aplikasi dan navigasi dasar tersedia.
- Login email/password dan registrasi Driver terhubung ke proyek Supabase staging khusus.
- Registrasi menyimpan profil, nomor WhatsApp, jenis kendaraan, dan nomor polisi.
- Status akun dan kendaraan otomatis berawal dari `pending`; Driver belum bisa menerima order.
- Form upload dokumen tersedia: foto profil, KTP, SIM, STNK, selfie bersama KTP, foto kendaraan depan, dan foto kendaraan samping.
- Dokumen disimpan di bucket privat `driver-private-documents`, dibatasi maksimal 10 MB per file dan hanya menerima JPG/PNG/WEBP.
- RLS membatasi upload, baca, ubah, dan hapus file ke folder milik Driver yang sedang login. Dokumen tidak menggunakan URL publik.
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
2. Bangun dashboard admin Driver dengan otorisasi admin yang aman untuk memeriksa dokumen dan menyetujui/menolak status.
3. Setelah alur verifikasi lolos, rancang order kendaraan dan status perjalanan di staging.

## Jenis kendaraan
Pickup, Blind Van, Engkel, dan Truk.

## URL aplikasi
https://jasaorangsuruhanjos-cmyk.github.io/MITRA-STAGING/driver-jos/
