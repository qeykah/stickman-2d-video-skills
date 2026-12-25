# Skill Pembuatan Video 2D Stickman

Repo ini berisi skill, katalog pilihan karakter, template naskah, contoh naskah orisinal, prompt gambar, prompt video, panduan SEO lima teknik, dan ceklist QC untuk membuat video animasi stickman full 2D.

Produksi memakai gambar AI yang digerakkan, bukan video teks langsung. Urutannya adalah kunci tokoh, kunci latar kosong, gambar tiap shot, gerakan tiap shot, lalu QC. Cara ini menjaga tokoh tetap sama antar shot dan mencegah hasil berubah menjadi 3D.

## Status jujur

- Isi repo adalah panduan dan template produksi.
- Repo ini bukan aplikasi dan tidak menjalankan generator gambar atau video.
- Hasil akhir tetap bergantung pada tool gambar dan tool video yang dipakai.
- Setiap frame wajib melewati QC sebelum digerakkan dan sebelum diterbitkan.
- Contoh naskah di repo ini orisinal dan bebas dipakai sebagai titik awal.

## Cara pakai di agent AI

1. Tempel isi `SKILL.md` ke agent AI sebagai instruksi skill.
2. Minta agent membuat tiga konsep dari satu ide, lalu pilih satu konsep.
3. Pilih satu karakter utama dan karakter pendukung dari `karakter/README.md`, lalu isi kartu tokoh dan kartu latar sebelum storyboard.
4. Pilih format Shorts 9:16 durasi 35-45 detik atau long 16:9 durasi 6-8 menit.
5. Gunakan template naskah yang sesuai format.
6. Buat gambar tiap shot memakai prompt gambar.
7. Periksa tiap gambar dengan ceklist QC.
8. Gerakkan hanya gambar yang lolos QC memakai prompt video.
9. Susun judul, deskripsi, hashtag, thumbnail, dan subtitle memakai panduan SEO.
10. Terbitkan hanya sesudah persetujuan pemilik kanal.

## Struktur folder

```text
.
├── README.md
├── SKILL.md
├── karakter/
│   ├── README.md
│   ├── 01-ezza-topi-merah.md
│   ├── 02-kucing-putih-kalung-merah.md
│   ├── 03-robot-kecil.md
│   ├── 04-nenek-lincah.md
│   ├── 05-pengantar-paket.md
│   └── 06-bulan-tersenyum.md
├── naskah/
│   ├── template-naskah-shorts.md
│   ├── template-naskah-long.md
│   ├── contoh-naskah-shorts.md
│   └── contoh-naskah-long.md
├── prompt/
│   ├── prompt-gambar-per-shot.md
│   ├── prompt-video-per-shot.md
│   ├── prompt-shorts.md
│   └── prompt-long.md
├── seo/
│   └── lima-teknik-seo.md
└── qc/
    └── ceklist-qc.md
```

## Alur produksi

### 1. Brief

Tentukan ide satu kalimat, penonton, durasi, rasio, dialog atau tanpa dialog, dan punchline akhir. Cerita harus terbaca walau suara dimatikan.

### 2. Kunci tokoh

Pilih karakter dari katalog `karakter/README.md` atau buat kartu tokoh baru. Catat bentuk wajah, warna pakaian, aksesori, ciri khas, dan ekspresi dasar. Ciri tokoh tidak berubah antar shot. Tokoh tambahan dibedakan lewat warna pakaian dan aksesori sederhana.

### 3. Kunci latar kosong

Buat latar tanpa tokoh untuk tiap lokasi. Catat posisi pintu, jendela, perabot utama, warna dinding, dan warna lantai. Posisi benda tetap antar shot.

### 4. Storyboard dan naskah

Tiap shot berisi nomor, durasi, aksi, ekspresi, dialog, teks layar, suara, dan gerakan. Total durasi dihitung sebelum produksi.

### 5. Gambar tiap shot

Satu prompt mandiri per shot. Urutannya gaya full 2D, tokoh terkunci, aksi, ekspresi, latar, komposisi, lalu negatif anti 3D.

### 6. Gerakan tiap shot

Satu prompt video per shot dari gambar yang sudah lolos QC. Sebutkan gerakan awal, gerakan akhir, arah gerak, kecepatan, perubahan ekspresi, dan garis gerak.

### 7. QC dan SEO

Periksa frame, konsistensi tokoh, anti 3D, audio, dan teks. Sesudah itu siapkan judul, deskripsi, hashtag, thumbnail, subtitle, dan rencana distribusi sah.

## Aturan utama

- Full 2D datar. Dilarang model 3D, CGI bervolume, tekstur realistis, dan pencahayaan fotorealistik.
- Tokoh, adegan, dan naskah wajib orisinal. Jangan menyalin karya orang.
- Tiap shot wajib gerakan nyata. Gambar diam yang hanya di-zoom atau di-pan bukan animasi.
- Demo satu shot dulu sebelum produksi besar.
- Musik dan efek suara harus berhak dipakai. Peringatan hak cipta tetap berlaku.
- Label konten AI mengikuti aturan platform bila video dibuat dengan AI.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk gerakan tokoh datar tetap hidup tanpa melanggar kunci full 2D.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
