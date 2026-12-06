# Pembaruan V20 – Kelembagaan RW 22 dan Kalender Pasaran Jawa

## Dasar data
- Struktur pengurus diambil dari PDF “STRUKTUR KEPENGURUSAN RW 22 PULESARI 2026-2030” yang diberikan pengguna.
- Nama, jabatan, pembagian RT, seksi, dan periode 2026–2030 ditampilkan mengikuti dokumen.
- PDF sumber disertakan di `assets/dokumen/`.

## Perubahan
- `kelembagaan.html`: bagan struktur RW 22 dan tabel pengurus diisi berdasarkan PDF. Tab direktori lembaga dan tugas-fungsi tetap menjadi ruang isian karena dokumen tidak memuat data tersebut.
- `kegiatan-agenda.html`: setiap tanggal kalender menampilkan pasaran Jawa di bawah tanggal Masehi; rincian tanggal menampilkan weton.
- `program-dusun.html`: ditambahkan pemilih tanggal untuk melihat weton/pasaran ketika merencanakan program.

## Perhitungan pasaran
Pasaran dihitung dari patokan 17 Agustus 1945 = Jumat Legi, dengan siklus Legi → Pahing → Pon → Wage → Kliwon. Ini menampilkan hari dan pasaran (weton), bukan konversi lengkap tanggal/bulan/tahun kalender Jawa. Referensi silang: Kalender Jawa Online Ki-Demang dan arsip kalender Jawa WetonJawa.

## Catatan
Tidak ada tanggal program atau kegiatan yang dibuat otomatis. Agenda hanya akan muncul setelah tanggal dan rincian resminya dimasukkan. Desain global V17 dipertahankan; tambahan CSS dibatasi pada komponen baru.
