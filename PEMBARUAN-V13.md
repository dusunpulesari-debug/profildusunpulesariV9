# Pembaruan V13 — Peta Potensi dan Data Penduduk

Pembaruan ini dibuat dari paket website yang diunggah dan spreadsheet penduduk yang diberikan pada percakapan ini.

## File yang diperbarui

- `data-penduduk.html` — memuat daftar nama dan jenis kelamin saja, dipisahkan berdasarkan pilihan RT 01 dan RT 02.
- `potensi-dusun.html` — menampilkan 8 pendopo yang telah dikonfirmasi berada di Pulesari dan 14 lokasi referensi yang status batas wilayahnya belum dipastikan.
- `peta-interaktif.html` — peta titik interaktif, pencarian lokasi, filter kategori, dan tautan ke Google Maps. Garis batas dusun tidak digambar.
- `README.md` dan `RELEASE-MANIFEST.json` — catatan pembaruan dan target GitHub Pages V8.

## Rekap data penduduk yang dimasukkan

| Wilayah | Total | Laki-laki | Perempuan |
|---|---:|---:|---:|
| RT 01 | 116 | 60 | 56 |
| RT 02 | 138 | 71 | 67 |
| **Total** | **254** | **131** | **123** |

Halaman publik hanya memuat nama dan jenis kelamin. Data NIK, tanggal lahir, nomor KK, tempat lahir, agama, pendidikan, pekerjaan, dan kolom lain dari file sumber tidak disalin ke website. Sheet data meninggal dan data pindah tidak dimasukkan ke daftar penduduk aktif. File Excel sumber juga tidak disertakan dalam ZIP.

## Langkah memasang ke GitHub

1. Unduh ZIP dan ekstrak di komputer.
2. Buka repository GitHub yang menjadi sumber GitHub Pages V8.
3. Pilih **Add file → Upload files**.
4. Unggah file hasil ekstrak ke root repository, bukan ZIP-nya.
5. Untuk file dengan nama sama, setujui penggantian (Replace).
6. Commit perubahan dan tunggu GitHub Pages memperbarui situs.
7. Buka halaman Data Penduduk, Potensi Dusun, dan Peta Interaktif untuk memeriksa tampilan desktop dan ponsel.

Peta membutuhkan koneksi internet untuk memuat tile OpenStreetMap dan pustaka Leaflet dari CDN. Tautan Google Maps di direktori tetap tersedia sebagai alternatif jika peta interaktif tidak termuat.
