---
name: hyperframes
description: Referensi HyperFrames (heygen-com/hyperframes), framework HTML-ke-video deterministik. Pakai saat membuat video MP4 dari HTML/CSS/JS dengan animasi seekable (GSAP, Anime.js, Three.js, Lottie), caption/overlay, atau render frame-exact untuk explainer dan konten sosial.
---

# HyperFrames (referensi library)

Sumber: https://github.com/heygen-com/hyperframes (Apache-2.0, HeyGen).
Syarat: Node.js 22+, FFmpeg di PATH. Komposisi adalah file HTML biasa;
CLI dijalankan via `npx`, proyek hasil scaffold tidak wajib punya `node_modules`.

## Alur dasar

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes preview   # preview browser live-reload
npx hyperframes render    # render MP4 (default ke renders/)
```

Opsi render yang sering dipakai: `--output <file>`, `--quality draft|high`,
`--fps 60`, `--format webm|mov|gif|png-sequence`, `--composition <file>`,
`--docker` untuk lingkungan Chrome/FFmpeg/font terkontrol (CI).

## Model komposisi

- Elemen terlihat membawa atribut timing: `data-start`, `data-duration`,
  `data-track-index` — kapan elemen muncul dan di track mana.
- Gerakan ditulis sebagai timeline yang **paused dan seekable** (GSAP, CSS,
  Lottie, Three.js, Anime.js, WAAPI). Renderer melompat ke tiap frame persis
  di headless Chrome lalu encode dengan FFmpeg — bukan merekam playback.
- Karena seek per frame, hasil deterministik: input sama, video sama.
  Jangan pakai `Date.now()`, `requestAnimationFrame` bebas, atau
  `Math.random()` tanpa seed; semua nilai harus fungsi dari waktu timeline.

## Hubungan dengan skill lokal

- `motion-formats` dan `threejs-animatic` sudah memakai jalur HyperFrames;
  skill ini adalah referensi CLI/kontrak rendernya.
- Alternatif React: lihat skill `remotion`. HyperFrames unggul saat komposisi
  lebih natural ditulis sebagai HTML/CSS biasa tanpa React, dan lisensinya
  Apache-2.0 tanpa ambang komersial.
- Repo juga menerbitkan skill agent (`npx hyperframes skills update` untuk
  core set); di lingkungan ini cukup pola di file ini, jangan install skill
  eksternal tanpa memeriksa isinya dulu.
