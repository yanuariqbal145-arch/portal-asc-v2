# ASC Astronomy Space Community — V3

Project website statis yang disiapkan untuk deployment ke Vercel.

## File
- `index.html`: website utama.
- `vercel.json`: konfigurasi deployment.
- `favicon.svg`: ikon tab browser.
- `.gitignore`: file yang diabaikan Git.
- `README.md`: panduan ini.

## Wajib sebelum deploy
Buka `index.html`, cari `const GROUP_LINK =`, lalu ganti URL contoh dengan tautan undangan grup WhatsApp/Telegram ASC yang aktif.

Formulir saat ini membuat kartu anggota di browser, bukan menyimpan data ke server/admin. Setelah pengunjung mengunduh kartu, browser diarahkan ke link grup yang dikonfigurasi.

## Deploy melalui GitHub
1. Ekstrak ZIP.
2. Buat repository baru di GitHub.
3. Unggah **isi folder project** ke root repository. Pastikan `index.html` dan `vercel.json` langsung terlihat di root.
4. Login ke https://vercel.com menggunakan GitHub.
5. Pilih **Add New → Project**, lalu impor repository.
6. Pilih Framework Preset **Other**. Untuk project statis ini, Build Command dan Output Directory dapat dikosongkan.
7. Klik **Deploy**.

## Fitur
- Profil komunitas dan topik eksplorasi astronomi.
- ISS Tracker melalui layanan publik Where the ISS at.
- Formulir pendaftaran.
- Pembuatan dan unduh kartu anggota PNG.
- Pengalihan ke grup setelah unduh kartu.

Koneksi internet diperlukan untuk data ISS. Belum ada backend atau database.
