## Portofolio Pribadi
- Nama : Ferrari Prayoga S
- NIM : 263040023
- Kelas : A
- Live : https://morax24.github.io/itw2026_project1_263040023/
- Repository : https://github.com/Morax24/itw2026_project1_263040023
- Pendidikan : Universitas Pasundan | Teknik Informatika

## 💬 Deskripsi
Mengembangkan situs web portofolio pribadi bertema *dark mode* yang responsif dan ringan, dibangun murni menggunakan HTML semantik dan CSS (tanpa JavaScript/framework) untuk menampilkan profil, keahlian, dan proyek yang telah dikerjakan.

## 💡 Desain
Palet warna :
- --bg: #0e1b2e;
- --card: #162844;
- --line: #2a4166;
- --text: #e8eef7;
- --muted: #9fb1cc;
- --accent: #ffb547;
- Alasan saya memilih warna tersebut : tema *deep navy blue* dipadukan dengan aksen *amber/orange* menciptakan kesan profesional, modern, dan teknologis khas *software engineer*. Latar gelap memberikan kenyamanan visual (mengurangi kelelahan mata), sedangkan aksen oranye memberikan kontras tinggi untuk menyorot tombol aksi, tautan, dan elemen penting.
- Font : Sora (heading) dan Figtree (teks isi) dari Google Fonts. Alasannya karena Sora memberikan kesan tegas dan modern pada judul, sedangkan Figtree mudah dibaca untuk paragraf berukuran kecil di layar HP maupun desktop.
- Layout & Responsif : kombinasi CSS Grid (kartu proyek dan keahlian) dan Flexbox (navbar dan tombol). Media query pada breakpoint 900px, 760px, dan 420px agar rapi di 360px, 768px, dan 1280px tanpa *horizontal scroll*. Menu hamburger tanpa JavaScript menggunakan teknik CSS *checkbox hack* (`:checked`).
- Interaksi & Animasi : `transition` 150–300ms pada *hover* tombol, kartu, dan tautan navigasi, serta `@keyframes fade` dan `@keyframes grow` untuk efek masuk di bagian Hero dan garis judul *section*.

## 📃 Kredit aset
- Font: Google Fonts (Sora dan Figtree)
- Ikon: SVG inline buatan sendiri (tanpa Font Awesome / Devicon)
- Gambar: foto pribadi dan tangkapan layar proyek sendiri
- Favicon: SVG data URI buatan sendiri

## 🤖 AI Log
| Tanggal | Tool | Untuk apa | Yang saya ambil |
| :--- | :--- | :--- | :--- |
| 2026-12-19 | Gemini | Review kesesuaian kode dengan spesifikasi tugas besar | Saran penghapusan JavaScript dan Font Awesome, diganti CSS *checkbox hack* dan SVG inline |
| 2026-12-21 | Gemini | Penyederhanaan struktur HTML menjadi 5 section wajib | Struktur ringkas Hero, About, Skills, Projects, Contact |
| 2026-12-23 | Gemini | Penyusunan format README dan dokumentasi | Template tabel AI Log dan palet warna |
| 2026-12-29 | Gemini | Audit form kontak dan penyesuaian tautan sosial | Perbaikan input email, tombol submit mailto, ganti WA ke Instagram |
| 2026-12-29 | Claude | Merapikan format README | Susunan bagian dan penulisan Markdown |

## 🏆 Bonus yang diklaim
- Dark mode: `css/style.css`
- Reduced motion: `@media (prefers-reduced-motion: reduce)` di `css/style.css`
- Tanpa JavaScript: HTML dan CSS murni, menu hamburger pakai CSS
- CSS Variables: `:root` di `css/style.css`
- Responsif: 360px / 768px / 1280px
- Lighthouse: ![Screenshot Lighthouse](img/lighthouse.png)
