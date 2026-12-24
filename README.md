# himsisfo-web-content

Konfigurasi awal Pages CMS tersedia di .pages.yml. Gunakan data/site.json untuk identitas dan data/*.json untuk daftar informasi publik.

Situs utama dan Redaksi membaca berkas di `data/` saat build. Workflow GitHub Pages mengambil direktori ini sebelum menjalankan build kedua situs.

Repositori ini memuat materi yang disetujui untuk publikasi. Simpan data aduan, identitas pelapor, dan catatan internal di tempat terpisah.
Isi data/forms.json dengan URL responden Google Forms (forms.gle atau docs.google.com/forms/). Nilai kosong menonaktifkan tombol. Untuk formulir gabungan, masukkan URL yang sama pada aspirasi dan pengaduan. Build ulang himsisfo-web setelah perubahan.
