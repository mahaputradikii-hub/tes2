# Villa Bumi Harian — Website Resmi (Cibodas, Lembang)

Website statis (HTML, CSS, JavaScript) tanpa backend. Tidak perlu build; cukup unggah semua file.

## Isi folder (semua sejajar, tanpa sub-folder)
`index.html`, `style.css`, `script.js`, `bumi-harian-logo-v2.glb` (model 3D), `bumi-harian-logo.webp/.png`, 4 foto album (`bumiharian-*.jpg`),
`og-image.jpg` (gambar pratinjau link), `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`,
`robots.txt`, `sitemap.xml`, `404.html`, `.nojekyll`.

## LANGKAH WAJIB sebelum go-live
Ganti teks `GANTI-DOMAIN-ANDA` dengan domain/alamat situs Anda (tanpa https://) di 3 file: `index.html`, `robots.txt`, `sitemap.xml`
(Ctrl+H / Find & Replace di editor). Ini dipakai untuk Google, serta gambar pratinjau saat link dibagikan di WhatsApp/Instagram/Facebook.
Contoh: `namadomain.com` atau `username.github.io/nama-repo`.

## Cara hosting
- **GitHub Pages:** unggah semua file ke root repo, Settings > Pages > Deploy from branch (main, folder /root). Domain sendiri: isi "Custom domain".
- **Netlify / Cloudflare Pages / Vercel:** seret-lepas folder ini (atau hubungkan ke repo). Tidak ada pengaturan build.
- Gunakan HTTPS (otomatis di layanan di atas).

## Setelah mengubah file
Naikkan penanda versi `?v=7` di `index.html` (cari `?v=`) agar browser pengunjung memuat file terbaru.
Jika pratinjau link WhatsApp masih lama, tempel link di https://developers.facebook.com/tools/debug/ lalu "Scrape Again".

## Fitur
Booking via WhatsApp (tarif Weekend/Weekday/Hari Raya & Tahun Baru/Custom), album foto + lightbox, daftar fasilitas, pricelist, menu bawah di HP,
logo 3D 360 derajat dan latar 3D (dimatikan otomatis di HP), smooth scrolling, navigasi keyboard, data terstruktur (schema.org) untuk Google.
