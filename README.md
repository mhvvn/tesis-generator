# Generator Tesis

Aplikasi web satu halaman untuk menyusun **proposal tesis (Bab I–III)** atau **tesis lengkap (Bab I–V + lampiran)**,
lengkap dengan cover, lembar pengesahan/persetujuan/pernyataan, abstrak, kata pengantar, daftar tabel/gambar/isi,
daftar pustaka (IEEE atau APA), dan lampiran. Hasilnya bisa diunduh sebagai **PDF (teks asli)** atau **Word (.docx)**.

Semua proses berjalan **di browser pengguna**. Tidak ada server, database, atau akun; isian disimpan otomatis
di penyimpanan browser (IndexedDB) pada perangkat itu saja.

---

## Struktur folder

```
generator-tesis/
├── index.html                 # seluruh aplikasi (HTML + CSS + JavaScript)
├── vendor/jspdf/              # pustaka jsPDF 2.5.1 (MIT) — disertakan agar bisa jalan tanpa internet
│   ├── jspdf.umd.min.js
│   └── LICENSE
├── server.js                  # server lokal sederhana, tanpa dependensi (opsional)
├── package.json               # skrip "npm start"
├── vercel.json                # header keamanan & cache untuk Vercel (opsional)
├── CHANGELOG.md               # daftar perubahan
└── README.md
```

---

## Menjalankan di komputer sendiri (lokal)

Pilih salah satu:

**A. Paling mudah — buka langsung**
Klik dua kali `index.html` (disarankan dibuka dengan Chrome atau Edge). Semua fitur berjalan, termasuk tanpa internet.

**B. Lewat server lokal (Node.js 18 ke atas)**

```bash
npm start
```

Lalu buka <http://localhost:3000>. Untuk port lain:

```bash
PORT=8080 npm start
```

(Di Windows PowerShell: `$env:PORT=8080; npm start`)

**C. Lewat Python (bila tidak ada Node.js)**

```bash
python -m http.server 3000
```

> Catatan: isian yang tersimpan otomatis terikat pada alamat yang dibuka. Isian di `file://…/index.html`
> tidak otomatis muncul di `http://localhost:3000`, dan sebaliknya. Gunakan **Simpan proyek (.json)** /
> **Buka proyek (.json)** untuk memindahkan isian antarperangkat atau antaralamat.

---

## Deploy ke Vercel

Proyek ini situs statis: **tidak perlu build**.

**Cara 1 — lewat GitHub**
1. Unggah folder ini ke repositori GitHub baru.
2. Di dasbor Vercel pilih **Add New → Project**, lalu impor repositori tersebut.
3. Framework Preset: **Other**. Build Command dan Output Directory dibiarkan kosong/bawaan.
4. Klik **Deploy**. Setiap `git push` berikutnya akan memperbarui situs otomatis.

**Cara 2 — lewat Vercel CLI**

```bash
npm i -g vercel
vercel          # deploy pratinjau (pertama kali akan diminta login & menautkan proyek)
vercel --prod   # deploy ke alamat produksi
```

`vercel.json` hanya menambahkan header keamanan dan cache untuk file `vendor/`; proyek tetap bisa
di-deploy tanpa file itu. Hosting statis lain (Netlify, GitHub Pages, Cloudflare Pages, server kampus)
juga bisa dipakai: cukup unggah isi folder ini.

---

## Fitur utama

- Satu aplikasi untuk proposal dan tesis lengkap (sakelar **Aktifkan Bab IV–V**), bisa menambah Bab VI dst.
- Paginasi otomatis: paragraf terpotong rapi antarhalaman, judul tidak tertinggal di dasar halaman,
  judul kolom tabel diulang di halaman berikutnya, nomor halaman Daftar Isi terisi otomatis.
- Pengaturan nomor halaman: atas/bawah, kiri/tengah/kanan, angka Arab/Romawi, angka awal,
  cover & lembar tanda tangan dihitung/disembunyikan/tidak dihitung, aturan halaman pembuka bab.
- Daftar Isi/Tabel/Gambar bisa diklik (di pratinjau, PDF, dan Word) + bookmark PDF.
- **Unduh PDF**: PDF teks asli (vektor) — tajam saat di-zoom, bisa dicari (Ctrl+F) dan disalin.
- **Unduh Word (.docx)**: dokumen Word asli (mode Word 2013+), teks/tabel/gambar bisa disunting.
- **Cetak / Simpan PDF (browser)**: muncul saat aplikasi dibuka langsung (lokal/Vercel), tidak di dalam bingkai.
- Penulisan ringan: `*miring*`, `**tebal**`, baris diawali `1.` / `a.` / `-` menjadi daftar,
  tabel dengan pemisah `|` atau tempel langsung dari Excel.
- Simpan otomatis di browser, simpan/buka proyek `.json`, data contoh fiktif, tampilan ponsel.

## Catatan & keterbatasan

- **Font PDF**: PDF memakai font Times bawaan pembaca PDF (tidak ditanam). Bila kampus mewajibkan PDF/A
  atau font tertanam, gunakan **Unduh Word → File → Save As → PDF** di Microsoft Word (centang PDF/A).
- Simbol di luar huruf Latin (mis. ✓) digambar sebagai potongan gambar kecil di PDF, sehingga tidak ikut
  terbaca oleh Ctrl+F.
- **Word** menyusun ulang baris teks sendiri; bila setelah disunting nomor Daftar Isi bergeser,
  tekan **Ctrl+A** lalu **F9** (Update Field).
- Font pratinjau: Times New Roman bila terpasang; bila tidak, Tinos dari Google Fonts (perlu internet)
  atau Liberation Serif/Times — ukuran hurufnya setara.
- Browser yang disarankan: Chrome atau Edge versi terbaru. Firefox dan Safari umumnya berjalan, namun
  hasil cetak lewat dialog browser bisa sedikit berbeda.

## Lisensi pihak ketiga

- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 — MIT License (lihat `vendor/jspdf/LICENSE`).
