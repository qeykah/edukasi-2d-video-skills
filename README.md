# Skills Video Edukasi 2D

Repo ini berisi skill, katalog pilihan karakter presenter, template naskah, contoh naskah orisinal, prompt gambar, prompt video, panduan SEO lima teknik, dan ceklist QC untuk membuat video edukasi animasi full 2D.

Video edukasi yang dimaksud mencakup fakta unik, sains, sejarah, geografi, hewan, teknologi, kesehatan umum, dan penjelasan konsep sehari-hari. Tujuannya membuat penonton paham, bukan hanya terkejut.

Produksi memakai gambar AI yang digerakkan, bukan video teks langsung. Urutannya adalah riset fakta, kunci tokoh, kunci latar, gambar tiap shot, gerakan tiap shot, lalu QC. Cara ini menjaga tokoh tetap sama antar shot dan mencegah hasil berubah menjadi 3D.

## Status jujur

- Isi repo adalah panduan dan template produksi.
- Repo ini bukan aplikasi dan tidak menjalankan generator gambar atau video.
- Hasil akhir tetap bergantung pada tool gambar dan tool video yang dipakai.
- Fakta wajib diriset dari sumber tepercaya sebelum naskah ditulis.
- Setiap frame wajib melewati QC sebelum digerakkan dan sebelum diterbitkan.
- Contoh naskah di repo ini orisinal dan bebas dipakai sebagai titik awal.

## Cara pakai di agent AI

1. Tempel isi `SKILL.md` ke agent AI sebagai instruksi skill.
2. Beri agent satu topik atau satu pertanyaan edukasi.
3. Minta agent meriset fakta dan mencatat sumbernya sebelum menulis naskah.
4. Minta agent menawarkan tiga sudut hook, lalu pilih satu.
5. Pilih satu karakter presenter dari `karakter/README.md`.
6. Pilih format Shorts 9:16 durasi 35-45 detik atau long 16:9 durasi 6-8 menit.
7. Gunakan template naskah yang sesuai format.
8. Buat gambar tiap shot memakai prompt gambar.
9. Periksa tiap gambar dengan ceklist QC.
10. Gerakkan hanya gambar yang lolos QC memakai prompt video.
11. Susun judul, deskripsi, hashtag, thumbnail, dan subtitle memakai panduan SEO.
12. Terbitkan hanya sesudah persetujuan pemilik kanal.

## Struktur folder

```text
.
├── README.md
├── SKILL.md
├── karakter/
│   ├── README.md
│   ├── 01-presenter-muda.md
│   ├── 02-profesor-lucu.md
│   ├── 03-robot-pintar.md
│   ├── 04-hewan-pemandu.md
│   ├── 05-anak-penasaran.md
│   └── 06-bumi-berbicara.md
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

### 1. Riset fakta

Cari minimal dua sumber tepercaya untuk klaim utama. Catat judul sumber, penerbit, tanggal, dan tautannya. Bedakan fakta terverifikasi, perkiraan ilmiah, legenda, dan spekulasi.

### 2. Brief

Tentukan satu pertanyaan utama, penonton, durasi, rasio, dan punchline fakta akhir. Satu video menjawab satu pertanyaan besar.

### 3. Kunci tokoh

Pilih presenter dari katalog `karakter/README.md` atau buat kartu tokoh baru. Ciri tokoh tidak berubah antar shot.

### 4. Kunci latar kosong

Buat latar tanpa tokoh untuk tiap lokasi. Catat posisi papan, peta, meja, jendela, dan benda utama. Posisi benda tetap antar shot.

### 5. Storyboard dan naskah

Hook pertanyaan mengejutkan pada 0-3 detik. Jawaban dibuka bertahap. Punchline fakta disimpan untuk akhir. Tiap shot berisi nomor, durasi, aksi, ekspresi, dialog, teks layar, angka, suara, dan gerakan.

### 6. Gambar tiap shot

Satu prompt mandiri per shot. Urutannya gaya full 2D, tokoh terkunci, aksi, ekspresi, latar, diagram bila perlu, komposisi, lalu negatif anti 3D.

### 7. Gerakan tiap shot

Satu prompt video per shot dari gambar yang sudah lolos QC. Sebutkan gerakan awal, gerakan akhir, arah gerak, kecepatan, perubahan ekspresi, dan animasi diagram.

### 8. QC dan SEO

Periksa fakta, angka, satuan, frame, konsistensi tokoh, anti 3D, audio, dan teks. Sesudah itu siapkan judul, deskripsi, hashtag, thumbnail, subtitle, dan rencana distribusi sah.

## Aturan utama

- Full 2D datar. Dilarang model 3D, CGI bervolume, tekstur realistis, dan pencahayaan fotorealistik.
- Tokoh, adegan, dan naskah wajib orisinal. Jangan menyalin karya orang.
- Fakta tidak boleh dikarang. Angka dan satuan wajib dicek.
- Judul penasaran tetapi jujur. Dilarang clickbait menyesatkan.
- Tiap shot wajib gerakan nyata. Gambar diam yang hanya di-zoom atau di-pan bukan animasi.
- Demo satu shot dulu sebelum produksi besar.
- Musik dan efek suara harus berhak dipakai. Peringatan hak cipta tetap berlaku.
- Label konten AI mengikuti aturan platform bila video dibuat dengan AI.
- Produksi besar dan publikasi menunggu persetujuan pemilik kanal.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk penjelasan visual bergerak dan diagram hidup yang mudah diikuti.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
