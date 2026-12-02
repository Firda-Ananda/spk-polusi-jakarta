# SPK Prioritas Pengendalian Polusi Udara DKI Jakarta

Aplikasi web Sistem Pendukung Keputusan (SPK) untuk menentukan prioritas wilayah pengendalian pencemaran udara di Provinsi DKI Jakarta. Perhitungan menggunakan metode Analytical Hierarchy Process (AHP) untuk pembobotan kriteria dan Simple Additive Weighting (SAW) untuk perangkingan wilayah berdasarkan 6 parameter ISPU (PM2.5, PM10, NO2, O3, SO2, dan CO).

Link aplikasi: https://spk-polusi-jakarta.vercel.app

## Susunan File dan Folder

- `app.py`
  File utama aplikasi Flask yang mengatur alur halaman web, penyimpanan session, upload file CSV, input manual, serta mengunci akses ke halaman hasil keputusan apabila rasio konsistensi AHP (CR) melebihi 0,10.

- `spk_engine.py`
  Berisi seluruh rumus perhitungan AHP (matriks perbandingan berpasangan skala 1-9, normalisasi bobot, uji konsistensi CI dan CR) serta perhitungan SAW (normalisasi benefit, nilai preferensi akhir, dan penentuan peringkat).

- `data/`
  Folder tempat menyimpan dataset bawaan komponen Indeks Standar Pencemar Udara (ISPU) Provinsi DKI Jakarta dalam format CSV.

- `templates/`
  Folder berisi seluruh halaman antarmuka HTML yang sudah disesuaikan agar rapi saat dibuka di laptop maupun HP:
  - `base.html`: kerangka utama tampilan dan menu navigasi.
  - `dashboard.html`: ringkasan data stasiun pemantauan, wilayah prioritas tertinggi, dan grafik peringkat.
  - `data.html`: halaman untuk upload file CSV baru, memuat ulang periode dataset, serta menambah, mengubah, atau menghapus data wilayah.
  - `ahp.html`: matriks perbandingan berpasangan yang otomatis menghitung nilai kebalikannya saat dipilih (menggunakan jQuery) beserta uji konsistensi bobot.
  - `keputusan.html`: daftar peringkat akhir wilayah beserta grafik kontribusi polutan dan saran tindakan pengendalian.
  - `perhitungan.html`: rincian langkah matematis AHP dan SAW untuk dicocokkan dengan perhitungan manual.

- `requirements.txt`
  Daftar library Python yang perlu diinstal (`Flask`, `pandas`, `numpy`).

- `.gitignore`
  Daftar file atau folder lokal yang tidak perlu ikut diunggah ke GitHub.

## Fitur Utama

1. Pengelolaan data wilayah menggunakan dataset ISPU Jakarta, unggah file CSV baru, atau input manual.
2. Pembobotan kriteria AHP dengan pengisian nilai kebalikan secara otomatis dan pengecekan batas konsistensi (CR <= 0,10).
3. Perangkingan wilayah dengan metode SAW lengkap dengan grafik dan rekomendasi pengendalian polutan dominan.
4. Halaman detail perhitungan yang menampilkan matriks mentah, matriks normalisasi, hingga matriks terbobot secara transparan.
