# I Love You Website

Website romantis dengan animasi dan musik yang dibuat dengan HTML, CSS, dan JavaScript.

## Cara Upload ke GitHub Pages

### 1. Buat Repository GitHub
1. Buka [GitHub.com](https://github.com)
2. Klik tombol "New" untuk membuat repository baru
3. Beri nama repository (misalnya: `i-love-you-website`)
4. Pilih "Public"
5. Jangan centang "Add a README file"
6. Klik "Create repository"

### 2. Upload File ke GitHub
**Cara 1: Menggunakan GitHub Desktop**
1. Download dan install [GitHub Desktop](https://desktop.github.com/)
2. Clone repository yang baru dibuat
3. Copy semua file dari folder `i-love-you-main` ke folder repository
4. Commit dan push ke GitHub

**Cara 2: Menggunakan Git Command Line**
```bash
# Clone repository
git clone https://github.com/username/i-love-you-website.git

# Masuk ke folder repository
cd i-love-you-website

# Copy semua file dari folder i-love-you-main
# (Copy manual semua file dan folder)

# Add semua file
git add .

# Commit
git commit -m "Initial commit"

# Push ke GitHub
git push origin main
```

**Cara 3: Upload Manual**
1. Buka repository di GitHub
2. Klik "Add file" → "Upload files"
3. Drag and drop semua file dan folder dari `i-love-you-main`
4. Klik "Commit changes"

### 3. Aktifkan GitHub Pages
1. Buka repository di GitHub
2. Klik tab "Settings"
3. Scroll ke bawah, cari "GitHub Pages"
4. Di "Source", pilih "Deploy from a branch"
5. Di "Branch", pilih "main" dan folder "/ (root)"
6. Klik "Save"
7. Tunggu beberapa menit sampai website aktif

### 4. Akses Website
Website akan tersedia di: `https://username.github.io/i-love-you-website`

## Struktur File
```
i-love-you-website/
├── index.html          # File utama
├── README.md           # File ini
├── hello.html         # File tambahan
└── src/
    └── assets/
        ├── music.mp3   # Musik background
        ├── opening.mp3 # Musik pembuka
        ├── video.mp4   # Video
        ├── wp1.png     # Wallpaper malam
        └── wp2.png     # Wallpaper siang
```

## Fitur Website
- ✅ Animasi window yang bisa di-drag
- ✅ Musik background otomatis
- ✅ Video romantis
- ✅ Wallpaper yang berubah sesuai waktu
- ✅ Jam digital
- ✅ Responsive design
- ✅ Efek blur background

## Troubleshooting

### Gambar Tidak Muncul
- Pastikan semua file gambar ada di folder `src/assets/`
- Pastikan nama file sesuai (wp1.png, wp2.png)
- Cek path di browser developer tools (F12)

### Audio/Video Tidak Bermain
- Pastikan file audio/video ada di folder `src/assets/`
- Beberapa browser memblokir autoplay, user harus klik dulu

### Error 404
- Pastikan nama file `index.html` benar (huruf kecil)
- Pastikan file ada di root folder repository

## Support
Jika ada masalah, buat issue di repository GitHub ini.

---
