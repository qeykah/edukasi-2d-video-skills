# Prompt Video Per Shot Edukasi 2D

Satu prompt video untuk satu gambar shot yang sudah lolos QC. Gerakan harus menjelaskan gagasan, bukan sekadar membuat gambar bergerak.

## Urutan prompt

1. Kunci gaya full 2D.
2. Gerakan awal presenter.
3. Gerakan akhir presenter.
4. Perubahan ekspresi.
5. Animasi diagram, peta, garis waktu, panah, atau perbandingan ukuran.
6. Arah dan kecepatan gerak.
7. Kamera diam atau geser datar sederhana.
8. Negatif anti 3D.

## Rangka prompt

```text
Animate this flat 2D educational illustration. Keep every character and object completely flat 2D with thick black outlines and unchanged locked features. The presenter [starting action] and then [ending action]. Face changes from [first expression] to [final expression]. The flat [diagram or map or timeline] animates step by step with simple arrows appearing one by one. Clear cartoon motion lines, smooth readable movement, static camera. Background stays a flat pastel 2D illustration. No 3D rotation, no CGI, no volumetric shading, no realistic texture, no photorealistic lighting, no realistic motion blur.
```

## Contoh pengisian

```text
Animate this flat 2D educational illustration. Keep every character and object completely flat 2D with thick black outlines and unchanged locked features. The robot presenter points at the Moon and then traces a curved orbit line around Earth with one hand. Face changes from curious to amazed. A red arrow appears toward Earth, then a cyan sideways arrow appears, then the curved orbit line draws itself step by step. Clear cartoon motion lines, smooth readable movement, static camera. Background stays a flat pastel dark blue space illustration. No 3D rotation, no CGI, no volumetric shading, no realistic texture, no photorealistic lighting, no realistic motion blur.
```

## Aturan gerakan edukasi

- Panah muncul mengikuti urutan narasi.
- Diagram tidak muncul sekaligus bila penjelasannya bertahap.
- Angka besar muncul saat narasi menyebut angka itu.
- Presenter menunjuk bagian yang sedang dijelaskan.
- Gerakan berhenti sejenak pada punchline fakta.
- Dilarang orbit kamera dan parallax bervolume.
- Dilarang morphing wajah, pakaian, peta, dan diagram.
- Shot gagal QC dibuat ulang dari gambar kuncinya.
