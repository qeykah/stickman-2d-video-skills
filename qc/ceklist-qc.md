# Ceklist QC Video Stickman 2D

QC dilakukan pada gambar tiap shot, hasil gerakan tiap shot, suara, teks, dan paket unggah. Frame gagal ditolak dan diulang. Jangan meneruskan frame gagal ke tahap berikutnya.

## Gerbang persetujuan

- [ ] Konsep dipilih pemilik sebelum produksi besar.
- [ ] Demo satu shot diperiksa sebelum semua shot dibuat, kecuali pemilik eksplisit memilih langsung.
- [ ] Biaya tool atau layanan disetujui sebelum dipakai.
- [ ] Publikasi disetujui pemilik kanal.
- [ ] Musik dan efek suara berhak dipakai.
- [ ] Label konten AI mengikuti aturan platform bila wajib.

## QC frame gambar

- [ ] Tokoh datar full 2D.
- [ ] Wajah lingkaran dan garis tepi hitam tebal bersih.
- [ ] Mata dan mulut sederhana dan terbaca dari jauh.
- [ ] Lengan dan kaki berupa garis sederhana.
- [ ] Pakaian warna rata dengan cel shading sederhana.
- [ ] Latar pastel 2D dan posisi benda sesuai kartu latar kosong.
- [ ] Kedalaman hanya dari perspektif gambar dan tumpang tindih bentuk datar.
- [ ] Komposisi sesuai rasio 9:16 atau 16:9.
- [ ] Area aman subtitle dan teks layar tidak tertutup tokoh penting.
- [ ] Tidak ada jari, tangan, atau kaki tambahan yang mengganggu.
- [ ] Tidak ada teks rusak hasil generator di dalam gambar.

## Konsistensi tokoh

- [ ] Bentuk wajah sama antar shot.
- [ ] Warna pakaian sama antar shot.
- [ ] Aksesori tetap tidak hilang atau berubah warna.
- [ ] Ciri khas tokoh tetap terlihat.
- [ ] Tokoh pendamping tidak tertukar warna atau aksesori.
- [ ] Benda pendamping tetap bentuk dan warnanya.
- [ ] Ukuran tokoh masuk akal dibanding pintu, meja, dan benda tetap.
- [ ] Ekspresi sesuai naskah.

## Anti 3D

- [ ] Tidak ada model bervolume.
- [ ] Tidak ada tekstur realistis.
- [ ] Tidak ada pencahayaan fotorealistik.
- [ ] Tidak ada bayangan 3D konsisten yang membuat benda terlihat nyata.
- [ ] Tidak ada wajah bervolume atau hidung menonjol realistis.
- [ ] Tidak ada rambut 3D.
- [ ] Tidak ada perabot bervolume realistis.
- [ ] Tidak terlihat seperti Pixar, anime 3D, clay, atau live action.
- [ ] Gerakan kamera tidak orbit dan tidak dolly 3D.

Bila satu tanda 3D kuat muncul, tolak frame dan ulangi prompt dengan negatif lebih tegas.

## QC gerakan video

- [ ] Gerakan awal dan akhir terlihat berbeda.
- [ ] Aksi utama sesuai storyboard.
- [ ] Arah gerak benar.
- [ ] Kecepatan gerak pas dan tidak melompat aneh.
- [ ] Ekspresi berubah mengikuti aksi.
- [ ] Garis gerak muncul pada gerakan cepat.
- [ ] Wajah, pakaian, dan aksesori tidak berubah selama bergerak.
- [ ] Benda latar tidak berpindah sendiri.
- [ ] Tidak ada rotasi 3D atau parallax bervolume.
- [ ] Shot bukan gambar diam yang hanya di-zoom atau di-pan.
- [ ] Durasi shot sesuai naskah.

## QC audio

- [ ] Dialog jelas dan tidak tertutup musik.
- [ ] Efek suara muncul tepat pada aksinya.
- [ ] Musik latar pelan dan berhak dipakai.
- [ ] Tidak ada bunyi pecah, dengung keras, atau jeda kosong panjang.
- [ ] Suara tokoh konsisten antar shot.
- [ ] Punchline punya jeda bunyi yang pas.

## QC teks dan subtitle

- [ ] Teks layar singkat dan terbaca.
- [ ] Teks tidak kepotong tepi.
- [ ] Teks aman dari tombol dan judul platform.
- [ ] Subtitle mengikuti dialog persis.
- [ ] Nama tokoh dieja konsisten.
- [ ] Tidak ada salah ketik pada judul dan thumbnail.

## QC cerita

- [ ] Hook terbaca dalam tiga detik pertama untuk Shorts.
- [ ] Tujuan tokoh jelas.
- [ ] Eskalasi terasa naik.
- [ ] Punchline terbaca walau suara dimatikan.
- [ ] Penutup menjawab masalah utama.
- [ ] Tidak menyalin tokoh, adegan, atau dialog karya orang.

## Keputusan QC per shot

```text
Shot:
Status: lolos atau tolak
Masalah:
Perbaikan prompt:
Perlu gambar ulang: ya atau tidak
Perlu gerak ulang: ya atau tidak
Catatan persetujuan:
```

Video hanya boleh lanjut ke penyuntingan akhir bila semua shot berstatus lolos atau masalahnya sudah diterima secara sadar oleh pemilik.
