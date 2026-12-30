# Portofolio Pribadi — Ferrari Prayoga Setiyawan

https://morax24.github.io/itw2026_project1_263040023/
| Identitas | Keterangan |
| --- | --- |
| Nama | Ferrari Prayoga Setiyawan |
| NIM | 263040023 |
| Kelas | A |
| Program studi | Teknik Informatika, Universitas Pasundan |
| Mata kuliah | Internet dan Teknologi Web (ITW) |
| Tugas | Proyek 1 |

## Isi website

| Bagian | Isi |
| --- | --- |
| [Home](https://morax24.github.io/itw2026_project1_263040023/#home) | Nama, foto profil, dan tombol menuju daftar proyek. |
| [About](https://morax24.github.io/itw2026_project1_263040023/#about) | Latar belakang, minat pada UI/UX, dan tujuan belajar pengembangan web. |
| [Skills](https://morax24.github.io/itw2026_project1_263040023/#skills) | HTML, CSS, JavaScript, PHP, MySQL, dan Unity. |
| [Projects](https://morax24.github.io/itw2026_project1_263040023/#projects) | Tangkapan layar, deskripsi singkat, dan tautan ke tiga karya. |
| [Contact](https://morax24.github.io/itw2026_project1_263040023/#contact) | Formulir nama, email, dan pesan serta tautan Instagram, email, dan GitHub. |

## Desain

### Palet warna

Saya memilih biru tua sebagai latar agar foto dan tangkapan layar proyek menonjol. Warna kuning jingga menandai tombol dan tautan yang dapat dipilih pengunjung. Saya menyimpan warna dan font utama sebagai variabel CSS di `:root` dalam [css/style.css](css/style.css).

| Variabel | Warna | Penggunaan |
| --- | --- | --- |
| `--bg` | `#0e1b2e` | Latar halaman dan kolom formulir |
| `--card` | `#162844` | Kartu dan latar formulir |
| `--line` | `#2a4166` | Garis pemisah dan batas elemen |
| `--text` | `#e8eef7` | Judul dan teks utama |
| `--muted` | `#9fb1cc` | Paragraf dan tautan navigasi |
| `--accent` | `#ffb547` | Tombol, garis bawah judul, dan penanda fokus |

### Tipografi

- **Sora** memberi bentuk yang tegas pada nama dan judul setiap bagian. Ukuran judul utama mengikuti lebar layar melalui `clamp(2.5rem, 6vw, 4.5rem)`.
- **Figtree** digunakan untuk paragraf, navigasi, dan formulir karena mudah dibaca pada ukuran kecil. Panjang paragraf dibatasi hingga `62ch` agar baris teks tetap nyaman dibaca di layar lebar.

### Tata letak responsif

Saya menggunakan CSS Grid untuk menyusun foto dan teks serta membagi kartu ke dalam kolom. Flexbox mengatur jarak antara tautan navigasi, tombol proyek, dan ikon kontak. Lebar konten dibatasi dengan `min(1080px, 92%)`.

CSS menggunakan pendekatan *desktop-first* dengan media query pada 900px, 760px, dan 420px. Berikut susunan yang ditetapkan dalam CSS untuk tiga ukuran acuan.

| Lebar layar | Navigasi | Skills | Projects |
| --- | --- | --- | --- |
| 1280px | Horizontal | 3 kolom | 3 kolom |
| 768px | Horizontal | 3 kolom | 2 kolom |
| 360px | Hamburger | 2 kolom | 1 kolom |

### Navigasi, interaksi, dan aksesibilitas

- Header menggunakan `position: sticky` agar tetap terlihat saat halaman digulir. `scroll-padding-top` menyediakan ruang untuk header saat pengunjung memilih tautan bagian.
- Pada layar selebar 760px atau kurang, label hamburger mengubah status checkbox. Selector `.nav-toggle:checked ~ .menu` menampilkan daftar tautan saat checkbox tercentang.
- Tautan, tombol, dan kartu menggunakan transisi 200 ms saat penunjuk diarahkan ke elemen. Menu hamburger menggunakan transisi 300 ms.
- Animasi `@keyframes fade` menampilkan nama dan foto profil secara bertahap dengan perubahan `opacity` dan `transform`.
- Setiap kolom formulir memiliki label yang terhubung melalui `for` dan `id`. Penanda fokus membantu pengguna keyboard mengenali elemen aktif.

## Kredit aset

### Font dan gambar

- [Sora](https://fonts.google.com/specimen/Sora) dan [Figtree](https://fonts.google.com/specimen/Figtree) melalui Google Fonts.
- Foto profil dan tangkapan layar proyek berasal dari dokumentasi pribadi.
- Gambar pada bagian About menampilkan desain antarmuka Diablo Cafe (`img/dc.png`).
- Favicon FPS dibuat sendiri menggunakan SVG yang disematkan sebagai data URI di `index.html`.

### Ikon keahlian

| Ikon | Nama file | Kreator atau sumber |
| --- | --- | --- |
| HTML | `html-5.png` | [Magnific di Flaticon](https://www.flaticon.com/free-icon/html_143655) |
| CSS | `css-3.png` | [Pixel perfect di Flaticon](https://www.flaticon.com/free-icon/css-3_732190) |
| JavaScript | `js.png` | [Magnific di Flaticon](https://www.flaticon.com/free-icon/js_5968292) |
| PHP | `php.png` | [PHP.net](https://www.php.net/images/logos/new-php-logo.png) |
| MySQL | `mysql.png` | [MySQL](https://www.mysql.com/common/logos/logo-mysql-170x115.png) |
| Unity | `unity.png` | [Logo.dev](https://www.logo.dev/search/brands/unity.com) |

### Ikon kontak

Sumber asli ikon Instagram (`ig.png`), Gmail (`gmail.png`), dan GitHub (`github.png`) belum terkonfirmasi

## Struktur Folder

- `itw2026_project1_263040023/`
  - [css/](css/)
    - [style.css](css/style.css) — Warna, tipografi, tata letak, animasi, dan responsif
  - [img/](img/)
    - `profil.jpeg` — Foto pada bagian Home
    - `dc.png` — Desain antarmuka Diablo Cafe pada bagian About
    - `html-5.png`, `css-3.png`, `js.png`, `php.png`, `mysql.png`, `unity.png` — Ikon Skill
    - `p1.png` — Game Memilah Sampah
    - `p2.png` — Trend Foto Kita Blur
    - `p3.png` — PULU PULU ADVENTURE
    - `ig.png`, `gmail.png`, `github.png` — Ikon kontak
    - `lighthouse_dekstop.png` — Tangkapan layar hasil audit Lighthouse
    - `lighthouse_mobile.png` — Tangkapan layar hasil audit Lighthouse
  - [index.html](index.html) — Halaman utama portofolio
  - [README.md](README.md) — Dokumentasi proyek

## AI Log

| Tanggal | Tool | Untuk apa | Yang saya ambil |
| --- | --- | --- | --- |
| 2026-12-29 | Gemini | Meninjau formulir dan tautan sosial | Perbaikan input email, penggunaan mailto, dan penggantian WhatsApp dengan Instagram. |

## Bonus yang diklaim
- ` Screenshot Lighthouse DEKSTOP `
![Screenshot Lighthouse DEKSTOP](img/lighthouse_dekstop.png)

- ` Screenshot Lighthouse MOBILE `
![Screenshot Lighthouse MOBILE](img/lighthouse_mobile.png)