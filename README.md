# Portofolio Pribadi — Ferrari Prayoga

- **Nama**      : Ferrari Prayoga S
- **NIM**       : 263040023
- **Kelas**     : A
- **Live**      : https://morax24.github.io/itw2026_project1_263040023/
- **Repository**: https://github.com/Morax24/itw2026_project1_263040023
- **Pendidikan**: Universitas Pasundan | Teknik Informatika

## 💬 Deskripsi
Mengembangkan situs web portofolio pribadi bertema *dark mode* yang responsif dan ringan, dibangun murni menggunakan HTML semantik dan CSS (tanpa JavaScript/framework) untuk menampilkan profil, keahlian, dan proyek yang telah dikerjakan.

## 💡 Desain

### Palet Warna (`:root`)
```css
--bg: #0e1b2e;
--card: #162844;
--line: #2a4166;
--text: #e8eef7;
--muted: #9fb1cc;
--accent: #ffb547;
Alasan pemilihan warna:
Tema deep navy blue dipadukan dengan aksen amber/orange dipilih untuk menciptakan kesan profesional, modern, dan teknologis khas software engineer. Latar gelap memberikan kenyamanan visual (mengurangi kelelahan mata), sedangkan aksen oranye memberikan rasio kontras tinggi untuk menyorot tombol aksi, tautan, dan elemen penting.

Font
Sora (Heading) & Figtree (Body text) via Google Fonts.

Alasan: Sora memberikan kesan tegas dan modern pada judul, sedangkan Figtree memiliki keterbacaan tinggi untuk paragraf berukuran kecil di layar HP maupun desktop.

Layout & Responsif
Menggunakan kombinasi CSS Grid (kartu proyek & keahlian) dan Flexbox (navbar & tombol).

Media Queries pada breakpoint 900px, 760px, dan 420px agar rapi di 360px, 768px, dan 1280px tanpa horizontal scroll.

Hamburger menu tanpa JavaScript menggunakan teknik CSS checkbox hack (:checked).

Interaksi & Animasi
transition pada hover tombol, kartu, dan tautan navigasi (150ms–300ms).

Animasi @keyframes fade dan @keyframes grow untuk efek masuk di bagian Hero dan garis judul section.

📃 Kredit Aset
Font: Google Fonts — Sora & Figtree

Ikon: SVG inline buatan sendiri (tanpa Font Awesome / Devicon)

Gambar: Foto pribadi & tangkapan layar proyek sendiri

Favicon: SVG data URI buatan sendiri

🤖 AI Log
Tanggal	Tool	Untuk apa	Yang saya ambil
2026-12-19	Gemini	Review kesesuaian kode dengan spesifikasi tugas besar	Saran penghapusan JavaScript & Font Awesome, diganti CSS checkbox hack dan SVG inline
2026-12-21	Gemini	Penyederhanaan struktur HTML menjadi 5 section wajib	Struktur ringkas Hero, About, Skills, Projects, Contact
2026-12-23	Gemini	Penyusunan format README & dokumentasi	Template tabel AI Log & palet warna
2026-12-29	Gemini	Audit form kontak & penyesuaian tautan sosial	Perbaikan input email, tombol submit mailto, ganti WA ke Instagram
🏆 Bonus yang diklaim
☑ Dark mode (css/style.css)
☑ Reduced motion (@media (prefers-reduced-motion: reduce) di css/style.css)
☑ Tanpa JavaScript (HTML & CSS murni, hamburger menu pakai CSS)
☑ CSS Variables di :root
☑ Responsif 360px / 768px / 1280px
☑ Lighthouse <img width="1236" height="702" alt="Screenshot 2026-12-29 173144" src="https://github.com/user-attachments/assets/441acdd2-224e-4829-8fdf-2b847204c900" />
