# ⚫🔴 Moch Noer Wahid - Mahasiswa Baru Teknik Informatika 🔴⚫

- **Nama:** Moch Noer Wahid
- **NIM:** 263040068
- **KELAS:** B
- **Halaman website:** https://mochnoerwahid07-cyber.github.io/itw2026_Project1_263040068/
- **Repository:** https://github.com/mochnoerwahid07-cyber/itw2026_Project1_263040068/tree/master

## ⚫ Deskripsi

website ini merupakan tugas dari mata kuliah internet teknologi web di Universitas Pasundan dengan dosen pengampu R. Shandika Galih Almaga, S.T.,M.T. Selain tugas kuliah website ini merupakan portofolio pribadi saya 

Website portofolio ini dibuat menggunakan 2 warna primer, yaitu hitam dan merah, saya terinspirasi dari film fiksi ilmiah, aksi dari India berjudul Ra.one dimana villain utamanya yang bernama Ra.one memiliki kostum hitam dan merah yang serasi


##  🔴 Fitur & Bagian Halaman

- **Home (Hero):** Perkenalan singkat dengan latar bertema merah-gelap.
- 
- **Tentang Saya (About):** Deskripsi profil dan foto avatar yang otomatis tersusun bertumpuk di HP serta sejajar menyamping di desktop.
- 
- **Background:** Riwayat pendidikan (SDIT At-Tawazzun, SMPT Darul Amal, SMAN 1 Surade, dan Universitas Pasundan) dengan kartu interaktif.
- 
- **Keahlian Saya (Skill):** Daftar keterampilan dasar (HTML, CSS, dan Fotografi).
- 
- **Proyek (Project):** Kumpulan karya/latihan beserta deskripsi dan tautan hasil proyek.
- 
- **Kontak (Contact):** Tombol tautan menuju Email dan Instagram.
- 
- **Navigasi Tetap (Fixed Bottom Navbar):** Menu navigasi di bagian bawah layar untuk berpindah antarbagian.


## ⚫ Teknologi yang Digunakan
- HTML5 (struktur semantik)
- CSS3 (Flexbox, `@media (min-width: 768px)`, `transition`, `transform: scale()`)
- GitHub & GitHub Pages (kontrol versi dan publikasi)

## 🔴 AI LOG // PORTFOLIO SYSTEM — RA.ONE THEME ⚫

> Catatan transparan mengenai penggunaan bantuan AI selama pengembangan website portofolio `itw2026_Project1_263040068`.

---

## ⚫ 01. Profil & Inspirasi Tema

| Parameter | Keterangan |
| :--- | :--- |
| **Proyek** | Website Portofolio Pribadi (`HTML5` & `CSS3`) |
| **Perangkat Kerja** | HP (Spck Editor) + Pengujian Browser & GitHub Pages |
| **Branch Deployment** | `master` |
| **Inspirasi Tema** | **Ra.One** — karakter antagonis berwarna **hitam dan merah** (nama karakter sama dengan judulnya, mirip konsep penamaan seperti *Naruto*) |
| **Palet Visual** | Latar gelap/hitam transparan (`rgba(0, 0, 0, ...)`), aksen merah gelap (`#7C0A02`), teks putih (`#FAFAFA`) untuk kontras baca |

---

## 🔴 02. Protokol Pengerjaan (Alur Mandiri)

Website ini **tidak dibuat penuh oleh AI**. Alur kerja yang diterapkan pada setiap tahap adalah:

1. **Build Mandiri** — Merancang konsep, menentukan tema Ra.One (hitam-merah), menulis struktur HTML/CSS, dan menguji tampilan sendiri.
2. **Riset Internet** — Mencari referensi terlebih dahulu saat menemui kendala kode atau aset.
3. **Konsultasi AI (Opsional)** — Berdiskusi dengan AI hanya ketika masalah masih belum terpecahkan, terjadi *bug* yang membingungkan, atau perlu memverifikasi pemahaman konsep.

---

## ⚫ 03. Log Bantuan AI (Debugging & Diskusi Konsep)

| Modul / Bagian | Masalah / Pertanyaan | Bantuan yang Diberikan AI |
| :--- | :--- | :--- |
| **Struktur & Setup Awal** | Penamaan file error di GitHub Pages, aturan heading, dan layout dasar | Penjelasan nama file huruf kecil tanpa spasi, aturan satu `<h1>` per halaman (`<h2>`–`<h4>` berurutan), `position: fixed` untuk navbar bawah, dan Flexbox `About` (`column-reverse` di HP, `row` di desktop). |
| **Background (Desktop)** | Kartu & logo sekolah (terutama SDIT At-Tawazzun) tidak ikut membesar di desktop | Melacak salah ketik `.container` dobel, `.school` yang terlewat, dan menjelaskan bahwa tanda koma (`,`) memutus awalan selector sehingga harus ditulis lengkap. |
| **Skill & Project** | Mengatur jarak antar kartu yang terlalu rapat atau melebar otomatis | Meluruskan perbedaan `flex-direction` dan `justify-content: space-between`, serta cara memakai `justify-content: center;` dengan `gap`. |
| **Contact (Tombol & Reset)** | Tombol `Email` & `Instagram` tidak bisa memanjang dan menyusut saat dibuat transparan | Menjelaskan `.kontakcard` butuh `width: 100%`, memindahkan posisi `all: unset;` (atau mengganti dengan `border: none;` & `font: inherit;`), serta memperbaiki typo `background-color`, `max-width`, `type`, dan `rgba(...)`. |
| **Animasi Kartu Sekolah** | Efek membesar terasa melompat walau sudah diberi `transition` | Menjelaskan `height: auto` ke piksel tidak bisa beranimasi mulus dan `transition` menimpa `transition-property`; solusi menggunakan `transform: scale(1.05)` pada `:hover` dan `:active`. |
| **Responsif & Deployment** | Tampilan di laptop teman masih seperti tampilan HP | Membantu membandingkan `localhost:7700` dengan situs live `github.io` sehingga diketahui laptop membuka versi lama; memastikan `@media (min-width: 768px)` aman dan memberi panduan update lewat HP ke branch `master` tanpa menghapus riwayat commit. |
| **Finishing & Dokumentasi** | Menautkan hasil proyek, kontak aktif, dan menyusun `README.md` | Memberi contoh penulisan tag `<a>` untuk tautan proyek/kontak, daftar pengecekan akhir (menghapus catatan teks liar), serta struktur Markdown untuk `README.md` dan `AI Log`. |

---

## 🔴 04. Kontribusi & Verifikasi Mandiri (Non-AI)

- Menentukan identitas visual dan inspirasi tema **hitam–merah dari karakter Ra.One**.
  
- Menyiapkan seluruh konten teks profil, riwayat pendidikan, ikon keahlian, deskripsi proyek, avatar, dan dokumentasi foto pribadi.
  
- Mengetik ulang, menyesuaikan angka ukuran/jarak/warna, serta menguji sendiri perubahan di Spck Editor, `Prabaca`, dan browser.

  
- Memverifikasi ulang saran AI secara mandiri (contoh: mengecek logo CSS langsung ke internet untuk memastikan arah angkanya sudah benar).

  
- Mengelola repositori GitHub, melakukan *commit* bertahap (memenuhi syarat minimal 15 *commit*), dan mempublikasikan halaman ke GitHub Pages.

---

**Status Sistem:** Siap dipresentasikan (HTML & CSS murni, responsif mobile-first, terpublikasi di GitHub Pages).



## Struktur File
```text
itw2026_Project1_263040068/
├── index.html
├── style.css
├── asset/
│   └── pic/        # Logo sekolah, ikon skill, avatar, dan gambar proyek
└── README.md

