# Pembaruan V25 — Perbaikan aset visual dan kesiapan GitHub/Google Sites

- Basis konten: Website Pulesari V23 (logo dan konten terbaru).
- Bagian Profil Dusun memakai versi V24 yang memulihkan banner Sejarah V18.
- Memulihkan 14 banner halaman dari paket V17.
- Memulihkan banner Sejarah Pulesari dari V18.
- Memulihkan foto gerbang/pendopo untuk bagian Profil Dusun → Tentang Dusun.
- Menempatkan seluruh halaman HTML di root ZIP agar `index.html` langsung dikenali GitHub Pages.
- Mempertahankan logo `logo-pulesari.png` di root.
- Seluruh gambar dan dokumen disertakan sebagai berkas lokal dalam folder `assets/`, dengan jalur relatif agar dapat dimuat saat situs di-host melalui GitHub Pages dan di-embed melalui Google Sites.
- Mempertahankan penulisan nilai TRADISI: T–Tentram, R–Ramah, A–Aman, DI–Dinamis, S–Sehat, I–Indah.
- Tidak mengubah data penduduk atau menambahkan batas administrasi yang belum terverifikasi.

Catatan teknis: aset dikemas bersama HTML dalam ZIP/repository, bukan diubah menjadi base64 inline di setiap HTML. Untuk GitHub Pages dan Google Sites, folder aset dengan jalur relatif adalah pendekatan yang lebih ringan dan mudah dipelihara.
