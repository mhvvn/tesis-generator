# Daftar Perubahan

Dibandingkan dengan file awal `Generator_PDF_Tesis.html`.

## Format naskah (mengikuti contoh laporan proyek)
- Kertas A4, Times New Roman 12 pt, spasi 2, margin kiri 4 cm / kanan 3 cm / atas & bawah 2,5 cm (bisa diubah).
- Cover: judul, jenis karya, logo, "DISUSUN OLEH / Nama / NIM" (Times New Roman, tebal), lalu fakultas,
  program studi, konsentrasi, universitas, kota, dan **tahun di baris tersendiri tanpa kata "TA"**.
- Lembar pengesahan, persetujuan pembimbing (1 atau 2 pembimbing), dan pernyataan keaslian.
- Abstrak/Abstract (opsional), Kata Pengantar, Daftar Tabel, Daftar Gambar, Daftar Isi.
- Bab dengan subbab (1.1) dan sub-subbab (1.1.1), gambar dan tabel bernomor per bab.
- Keterangan **"Gambar x.y" / "Tabel x.y" tebal hitam**, judulnya miring; posisi keterangan tabel atas/bawah.
- Daftar Pustaka gaya IEEE (urut sitasi) atau APA (urut abjad otomatis), Lampiran dengan gambar.
- Data contoh diganti menjadi **fiktif** (Universitas Contoh Jakarta); judul aplikasi "Generator Tesis"
  dengan subjudul umum (tidak khusus satu program studi).

## Satu aplikasi: proposal dan tesis lengkap
- Mode **Proposal (Bab I–III)** dan **Tesis Lengkap (Bab I–V + lampiran)** digabung; sakelar
  "Aktifkan Bab IV–V" langsung menampilkan halaman bab tambahan dan menyesuaikan jenis karya serta
  kalimat persetujuan. Bab VI dan seterusnya bisa ditambahkan. Isi Bab IV–V tidak hilang saat dimatikan.

## Mesin halaman (menggantikan pemotongan html2pdf)
- Paginasi otomatis: paragraf dipotong antarhalaman tanpa menyisakan satu baris tunggal, judul selalu
  bersama teks sesudahnya, tabel panjang berlanjut dengan judul kolom diulang.
- Nomor halaman di Daftar Isi/Tabel/Gambar **terisi otomatis** (sebelumnya diketik manual).
- Pengaturan nomor halaman: posisi atas/bawah dan kiri/tengah/kanan; angka Arab, romawi kecil, romawi
  besar; mulai dari angka tertentu; cover & lembar tanda tangan bisa dihitung, disembunyikan, atau tidak
  dihitung; nomor di halaman pembuka bab sama/disembunyikan/bawah-tengah; dua preset siap pakai.

## Navigasi
- Entri Daftar Isi, Daftar Tabel, dan Daftar Gambar **bisa diklik** di pratinjau, di PDF, dan di Word.
- PDF memiliki **bookmark** (panel navigasi) untuk bagian awal, bab, subbab, pustaka, dan lampiran.
- Baris "BAB X" di Daftar Isi selalu satu halaman dengan judul babnya.

## Ekspor
- **Unduh PDF** kini menghasilkan **PDF teks asli (vektor)**, bukan gambar: tajam di zoom berapa pun,
  bisa dicari dan disalin, ukuran file jauh lebih kecil (contoh 22 halaman: 3,6 MB → ±160 KB), lebih cepat.
- **Unduh Word (.docx)** baru: dokumen Word asli (mode Word 2013+, bukan Compatibility Mode) dengan section
  dan nomor halaman sesuai pengaturan, Heading 1–3, Daftar Isi bertaut dengan field nomor halaman,
  tabel dengan judul kolom berulang, gambar, dan tanda tangan.
- Cetak lewat browser: halaman kosong di akhir dihilangkan; tombol hanya tampil bila fitur cetak tersedia.

## Kenyamanan & perbaikan
- Simpan otomatis ke penyimpanan browser (IndexedDB) dengan migrasi dari versi lama; simpan/buka proyek `.json`.
- Penulisan ringan: `*miring*`, `**tebal**`, daftar bernomor/huruf/butir, tabel dari Excel.
- Unggah gambar dengan pengecilan otomatis bila terlalu besar.
- Konfirmasi dua klik (dialog konfirmasi browser tidak selalu tersedia).
- Perbaikan tab Form/Pratinjau di ponsel yang sebelumnya tidak pernah tampil, serta tombol sisip
  yang tadinya selalu terlihat.

## Paket proyek
- jsPDF disertakan di `vendor/` (berjalan tanpa internet, CDN hanya cadangan); html2canvas tidak dipakai lagi.
- `server.js` (server lokal tanpa dependensi), `package.json` (`npm start`), `vercel.json`, README.
