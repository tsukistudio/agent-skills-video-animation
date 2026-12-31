---
name: line-art-animation
description: Referensi line-art-animation (JDhruv14/line-art-animation), ilustrasi line art hidup. Pakai saat membuat komponen SVG animasi tinta di atas kertas — figur berjalan/naik kendaraan/bereaksi, adegan siklus siang-malam interaktif — atau me-rendernya jadi video dan mencocokkan gerakan klip referensi.
---

# Line-Art Animation (referensi library)

Sumber: https://github.com/JDhruv14/line-art-animation (MIT, JDhruv14).
Plugin agent plus library TypeScript kecil: semua digambar langsung
sebagai SVG, jadi tajam di ukuran berapa pun dan merespons pointer.
Syarat: Node 22.18+; skill dan MCP server lokalnya jalan tanpa
`npm install`. Preview contoh butuh dependensi npm, capture butuh
Chrome/Chromium, encode video dan analisis klip butuh FFmpeg.

## Pola pemakaian

- Isi repo: skill `skills/line-art-animation/` beserta `references/`
  (workflow, aturan gaya, panduan gerak, adegan, verifikasi, mencocokkan
  klip referensi, render video), library `lib/` empat modul TypeScript
  tanpa dependensi — primitif gambar (`ink.ts`), solver jalan/lari
  (`gait.ts`), pegas/pendulum/angin (`motion.ts`), palet waktu hari
  (`daynight.ts`) — contoh `examples/walker/` (satu figur ±150 baris,
  klik untuk angkat topi) dan `examples/village/` (adegan penuh: deret
  machiya, kedai teh, pemandian tepi kanal, warga berjadwal, kucing,
  burung, tukang perahu, jendela menyala, refleksi, belasan interaksi),
  script capture deterministik dan pengukur klip, serta MCP server lokal
  (`mcp/server.mjs`, stdio, tanpa kredensial/jaringan) untuk membaca kit.
- Kunci gaya tinta: figur digambar di ruangnya sendiri (±95 unit, kaki
  di y=120) lalu ditempatkan ke adegan dengan transform; anggota badan
  adalah dua goresan pena terbuka mengelilingi kurva lewat sendi —
  itulah yang membuatnya terbaca sebagai tinta tangan.
- Gerakan diselesaikan, bukan dianimasikan asal: `gait()` menghitung
  kaki sehingga kaki yang menapak bergeser mundur persis secepat laju
  perjalanan (kaki tidak meluncur), kaki ayun berayun melewatinya.
  Pakai pola solver seperti ini untuk jalan/lari yang meyakinkan.
- Adegan siang-malam: seret matahari/bulan untuk mengubah waktu,
  pointer menimbulkan angin, klik figur/jendela/bel angin/kucing/burung/
  air untuk reaksi. Flag URL contoh: `?start=0.9` waktu awal (0 tengah
  malam, 0.5 tengah hari), `?tau=0.5` mengunci waktu, `?day=30` satu
  hari penuh 30 detik, `?debug` melangkah manual.
- Render video deterministik: jalankan preview (`npm run dev`), capture
  frame dengan `node scripts/capture.ts <url> <folder> <jumlah frame>
  <fps> <lebar> <tinggi>` — script menggerakkan headless Chrome lewat
  DevTools protocol dan memajukan adegan tepat satu frame antar
  screenshot, jadi hasil tidak tergantung kecepatan mesin — lalu encode
  dengan FFmpeg (libx264, yuv420p, faststart).
- Mencocokkan klip referensi: `node scripts/clip.ts period|blobs ...`
  mengukur panjang loop dan gumpalan gelap per frame (mis. kaki),
  `scripts/frames.sh` mengeluarkan frame dengan grid ukur; resample
  berdasarkan waktu karena klip sosial umumnya variable-frame-rate,
  lalu cek gambar kita dengan mode overlay terhadap klip.
- Instalasi plugin per klien ada di README (marketplace lokal Codex/
  Claude Code/dll.); di lingkungan ini jangan jalankan instalasi itu,
  cukup pola di file ini. Bila dipakai, clone per proyek dan jalankan
  build/capture di folder proyek yang bisa ditulis.

## Hubungan dengan skill lokal

- Alternatif gaya ringan dan puitis untuk explainer/Shorts: padukan
  dengan `hyperframes`/`remotion` untuk komposisi dan caption, atau
  render langsung dengan pola capture deterministik di atas.
- Kerabat gaya: `comic-book-style`, `cartoon-style`, `stop-motion-craft-style`;
  untuk explainer bergaya channel viral lihat `code-3d-explainer` (termasuk bagian pola repo explainer-video/doorlessai di dalamnya), untuk
  film pendek naratif lihat `cinecode`.
- Cocok untuk visual channel edukasi bertema alam/desa/siklus hari dan
  konten brand produk bernuansa pasar/dapur tradisional, dengan adegan
  dan karakter dibuat sendiri.
- Beda dari `blender-animation` (bekas `animation`, lihat references/merged-animation.md di skill itu) (animasi game-ready di Blender: walk/run/combat/NLA), `animejs` (library tween JavaScript generik untuk CSS/SVG/Canvas), dan `stickman-video` (figur stickman SVG berengsel untuk Shorts viral). Line-art unik di gaya tinta SVG di atas kertas, solver gait anti-selip, dan adegan siang-malam interaktif, jadi tetap berdiri sendiri.
