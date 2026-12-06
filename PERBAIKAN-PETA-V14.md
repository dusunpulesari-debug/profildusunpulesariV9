# Pembaruan V14 — Perbaikan peta interaktif

## Masalah yang diperbaiki

Pada tampilan peta V13, tile dari `tile.openstreetmap.org` menampilkan panel 403 / Access blocked. Ini berasal dari layanan tile eksternal, bukan dari koordinat pendopo atau logika filter marker. Kebijakan OpenStreetMap menjelaskan bahwa tile standar dapat diblokir bila ketentuan identifikasi, referer, cache, atau beban layanan tidak terpenuhi.

## Perbaikan

- Mengganti latar tile ke layanan OpenStreetMap France gaya `osmfr` (`https://{s}.tile.openstreetmap.fr/osmfr/{z}/{x}/{y}.png`).
- Menampilkan atribusi OpenStreetMap dan OpenStreetMap France pada kontrol peta.
- Menambahkan meta referrer `strict-origin-when-cross-origin`.
- Menambahkan latar koordinat bergaya hijau lembut sebagai fallback visual jika tile tidak tersedia.
- Setelah beberapa kegagalan tile, peta menampilkan pesan bahwa daftar titik tetap dapat digunakan.
- Marker, kategori, pencarian, daftar koordinat, dan tautan Google Maps tidak diubah.

## Batasan

Tile eksternal memerlukan koneksi internet dan tunduk pada aturan penggunaan serta ketersediaan penyedia. Pemeriksaan visual langsung di situs publik tetap perlu dilakukan setelah berkas V14 diunggah ke GitHub Pages. Container pengembangan ini tidak dapat menguji permintaan tile eksternal secara langsung.

## Cara menerapkan

1. Ekstrak ZIP V14.
2. Unggah isi folder ke root repository GitHub Pages yang sama dengan rilis V13.
3. Ganti file bernama sama, terutama `peta-interaktif.html` dan `README.md`.
4. Commit, tunggu GitHub Pages selesai deploy, lalu buka ulang halaman Peta Interaktif dengan hard refresh.
