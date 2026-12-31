---
name: cinecode
description: Referensi cinecode (sarpstar/cinecode), ide jadi film pendek dari kode. Pakai saat mengubah satu ide/brief menjadi film pendek, explainer, iklan produk, video YouTube panjang, atau musik video yang seluruh frame-nya dibangun agent dengan kode dan di-render jadi MP4.
---

# cinecode (referensi library)

Sumber: https://github.com/sarpstar/cinecode (MIT, Sarp Yıldız).
README utama berbahasa Turki (ada versi Inggris/Tionghoa/Jepang).
Dirancang untuk agent coding (paling baik di Claude Code, juga Cursor;
pengguna lain menjalankannya di Codex/Antigravity). Tidak wajib layanan
berbayar; voice-over opsional memakai kunci Gemini sendiri, ElevenLabs,
atau suara gratis. Di lingkungan ini voice-over tetap mengikuti aturan
user (suara asisten, bukan ElevenLabs).

## Pola pemakaian

- Input cukup satu kalimat ide atau brief lengkap. Agent tidak langsung
  render: ia mengajukan beberapa pertanyaan pilihan (pembacaan ide,
  bahan visual — 3D ber-lighting nyata, animasi 2D, cat, tinta, kertas,
  clay, motion graphics, piksel — durasi/format, tampilan, suara/musik)
  dengan jawaban rekomendasi bertanda ★, lalu menunjukkan rencana
  beat per detik dan kartu sutradara yang bisa diubah baris per baris,
  dan dua adegan pertama sebagai frame untuk disetujui sebelum sisanya
  dibangun.
- Dua mode: mode Cepat (satu file untuk seluruh film, draft resolusi
  rendah, 1-2 revisi; cocok di bawah ~1 menit sampai ~3 menit, klip
  sosial, explainer, iklan) dan mode Film (roadmap + naskah lengkap
  disetujui dulu, produksi bertahap dengan persetujuan atau sekali jalan
  sampai draft; untuk film panjang multi-adegan, dokumenter, riset dan
  materi arsip). Rentang hasil 15 detik sampai 10 menit lebih.
- Ciri khas anti-generiknya: ide dibenturkan dengan satu hal nyata acak
  dari dunia (artefak museum, hewan, foto antariksa, penemuan lama,
  tempat bersejarah, kerajinan) supaya tafsirnya tidak yang pertama
  terpikir semua orang, dan tiap usulan dibandingkan dengan film yang
  pernah dibuat supaya tidak mengulang diri.
- Draft di-render lalu diperiksa (gerakan sejak frame pertama,
  loudness, keterbacaan, pengulangan) dan ditonton penonton independen
  "mata dingin"; catatan revisi hanya mengubah bagian yang disentuh.
  Final: ukuran penuh, mastering -14 LUFS, dan file kredit untuk
  deskripsi video.
- Kemampuan lain yang dicatat README: video panjang YouTube dengan
  naskah teriset bersumber dan peta rasa penasaran, iklan produk dengan
  uji kekhasan merek dan versi 9:16/1:1/16:9, explainer vertikal
  30-60 detik, musik video mengikuti grid beat, membuat ulang bentuk
  video referensi dari pengukurannya (bukan dari frame-nya), dan
  mengedit rekaman sendiri dari transkrip per kata.
- Instalasi per proyek saja saat dipakai (clone repo dan ikuti panduan
  agent di README setelah memeriksa isinya); jangan jalankan script
  instalasi repo atau install paket berat global tanpa persetujuan.

## Hubungan dengan skill lokal

- Ini pola orkestrasi produksinya; mesin render frame-dari-kode di
  lingkungan ini tetap `hyperframes` (HTML) atau `remotion` (React),
  dengan `blender-animation` (bekas `animation`, lihat references/merged-animation.md di skill itu), `threejs-animatic`, dan `caption-styles`.
- Untuk explainer bergaya channel viral tertentu lihat
  `code-3d-explainer` (termasuk bagian pola repo explainer-video/doorlessai di dalamnya); untuk Shorts kartun/Minecraft lihat
  `shorts-studio`; ide awal bisa digali dengan `brainstorming`.
- Alur tanya-jawab, persetujuan dua adegan pertama, dan review draft
  sebelum final sejalan dengan gerbang review user: tunjukkan dulu,
  upload hanya setelah disetujui.
- Beda dari film-dari-kode lain: `blender-code-film` khusus film 3D Blender via Python, `code-path-traced-film` khusus renderer path-tracer WebGL buatan sendiri, dan `code-3d-explainer` khusus explainer 3D/fakta. Cinecode unik sebagai lapisan orkestrasi medium-agnostik (tanya-jawab pilihan, kartu sutradara, mode Cepat/Film, anti-generik) yang bisa memakai mesin-mesin itu; karena itu tetap berdiri sendiri, bukan digabung ke salah satu renderer.
