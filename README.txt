BROILERKU LANDING PAGE

Struktur wajib di GitHub:
index.html
styles.css
script.js
assets/logo.svg
assets/hero-farm.svg

PENTING:
1. Upload ISI folder ini ke root repository, bukan folder pembungkusnya.
2. Pastikan folder bernama tepat "assets" dan kedua file SVG ada di dalamnya.
3. Pastikan nama file tepat: styles.css dan script.js (huruf kecil).
4. index.html memanggil file dengan alamat relatif ./styles.css, ./script.js, dan ./assets/...
5. Setelah upload, commit/push. Cloudflare akan melakukan deploy ulang.
6. Ganti alamat email halo@broilerku.id di index.html dengan email/WhatsApp resmi sebelum dipublikasikan.
7. Jika sudah terlanjur ada file lama, timpa dengan semua file dari paket ini.

Pengaturan Cloudflare untuk situs statis:
Framework preset: None
Build command: kosong
Build output directory: / atau . sesuai pilihan dashboard.
