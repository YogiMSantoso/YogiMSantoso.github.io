# Cyber Security & Network Engineer Portfolio Web

Portofolio web modern, ringan, dan responsif dengan tema **Cyber Dark Mode**, siap di-deploy secara gratis ke **Vercel**.

---

## 📁 Struktur Folder Project

```text
cybersec-portfolio/
├── index.html     # Halaman utama portofolio (HTML5 + Tailwind CSS + Lucide Icons)
├── vercel.json    # Konfigurasi routing & security headers untuk Vercel
└── README.md      # Panduan kustomisasi & deployment
```

---

## 🚀 Cara Melihat Web di Komputer (Preview Lokal)

Tidak butuh instalasi dependency atau Node.js yang ribet:
1. Buka folder `cybersec-portfolio`.
2. Klik dua kali (double click) file **`index.html`** untuk membukanya di browser favoritmu (Chrome, Edge, Firefox, Brave).
3. Web langsung tampil dan berfungsi!

---

## ✏️ Cara Mengubah Data & Info Pribadi

Buka file `index.html` menggunakan code editor (seperti VS Code atau Notepad), lalu sesuaikan bagian berikut:

1. **Nama & Title**:
   - Cari kata `[Nama Kamu]` dan ganti dengan namamu.
   - Sesuaikan bio dan role.
2. **Keahlian (Skills & Tools)**:
   - Tambah atau kurangi badge di section `<section id="skills">`.
3. **Proyek & Home Lab**:
   - Sesuaikan judul lab, deskripsi, dan link GitHub / dokumentasi di section `<section id="projects">`.
4. **Sertifikasi**:
   - Tambahkan sertifikasi yang sudah kamu miliki atau sedang dipersiapkan di `<section id="certs">`.
5. **Kontak & Media Sosial**:
   - Ubah `emailkamu@example.com` dengan email aslimu.
   - Ganti link LinkedIn, GitHub, dan TryHackMe dengan URL profilmu.

---

## 🌐 Cara Hosting Gratis ke Vercel

Ada dua cara mudah untuk deploy:

### Cara 1: Menggunakan GitHub (Sangat Direkomendasikan)
1. Buat repository baru di [GitHub](https://github.com) (misal: `my-portfolio`).
2. Masukkan semua file di folder `cybersec-portfolio` ke repository tersebut:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/my-portfolio.git
   git push -u origin main
   ```
3. Buka [vercel.com](https://vercel.com) dan login menggunakan akun GitHub-mu.
4. Klik tombol **"Add New..."** -> **"Project"**.
5. Pilih repository `my-portfolio` yang baru saja kamu push, lalu klik **"Deploy"**.
6. Dalam hitungan detik, websitemu akan aktif di URL `https://my-portfolio-xxx.vercel.app`! Setiap kali kamu update code di GitHub, Vercel akan otomatis meng-update websitemu.

### Cara 2: Langsung Lewat Terminal (Vercel CLI)
Jika kamu punya Node.js / npm:
1. Buka terminal di dalam folder `cybersec-portfolio`.
2. Jalankan perintah:
   ```bash
   npx vercel
   ```
3. Ikuti petunjuk di terminal (Login, pilih scope, set project name).
4. Selesai! URL live websitemu langsung muncul di terminal.
