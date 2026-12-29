# JOS Driver — Staging Preview

Aplikasi Driver JOS dibuat sebagai aplikasi terpisah dengan acuan visual Portal Mitra JOS: palet hijau, panel, navigasi bawah, struktur halaman, dan identitas JOS.

## Status
- UI/PWA preview sudah dibuat.
- Login dan registrasi belum dihubungkan.
- Order, penerimaan order, GPS, status perjalanan, pendapatan, dan notifikasi belum diaktifkan.
- Tidak ada koneksi ke Supabase pada halaman preview ini.
- Tidak ada data order contoh.
- Tidak mengubah aplikasi Mitra atau aplikasi pelanggan.

## Tahap integrasi berikutnya
Sebelum mengaktifkan akun, order, dan GPS, siapkan backend staging yang benar-benar terisolasi dari database produksi. Repositori MITRA-STAGING saat ini berisi kode yang masih memiliki beberapa query ke proyek Supabase JOS aktif, sehingga tidak boleh dijadikan backend uji Driver secara langsung.

## Jenis kendaraan rencana
Pickup, Blind Van, Engkel, dan Truk.

## URL
Setelah GitHub Pages pada repositori MITRA-STAGING memublikasikan direktori ini, halaman dapat dibuka melalui:
https://jasaorangsuruhanjos-cmyk.github.io/MITRA-STAGING/driver-jos/
