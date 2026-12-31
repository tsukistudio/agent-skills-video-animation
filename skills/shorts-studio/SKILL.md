---
name: shorts-studio
description: Referensi Shorts Studio Skills (fahniazz/shorts-studio-skills), Shorts kartun 3D dan Minecraft dari kode. Pakai saat membuat Shorts/TikTok/Reels vertikal berupa cerita kartun 3D, cerita Minecraft, caption sinkron per kata, atau naskah Shorts Minecraft.
---

# Shorts Studio (referensi library)

Sumber: https://github.com/fahniazz/shorts-studio-skills (MIT, Fahni;
README juga tersedia Bahasa Indonesia).
Empat skill agent (Claude Code, Codex, Gemini CLI) plus engine render
Minecraft. Gambar dirender three.js di dalam Remotion di PC sendiri —
tanpa generator video AI dan tanpa stock footage. Syarat: Git dan
Node.js 20+.

## Pola pemakaian

- Empat skill-nya: `cartoon-3d-short` (cerita kartun vertikal 55-70
  detik, karakter 2D di dunia 3D; formula naskah, voice-over, shot
  plan, kamera, preset akting, mix suara, agent QA, render final;
  tampilan painted/PBR/paper diorama/voxel Minecraft), `captions`
  (caption sinkron per kata sebagai klip green-screen terpisah, opsional
  ProRes 4444 alpha, untuk After Effects, dijauhkan dari UI Shorts),
  `minecraft-shorts` (naskah Shorts Minecraft Inggris/Indonesia lima
  format — "what happens if", tangga evolusi "how you built X", kaskade
  pertahanan "how to stop X", explainer mekanik, review mod — dengan
  agent pencari ide dan pengkritik naskah, fact-check, daftar tes
  in-game, shot list Replay Mod, dan loop performa 7 hari), dan
  `minecraft-story` (video cerita Minecraft ±2:15 gaya "in this
  world/town", code-first).
- Jalur render `minecraft-story` default (R): seluruh video dirender di
  Remotion dengan engine voxel bawaan repo (blok, mob, 70+ gerakan
  akting, kamera, air/lava, partikel, tampilan akhir), tanpa menjalankan
  game; alurnya VO dikunci dulu, shotlist satu dunia, agent bangun
  paralel, keying per bagian dengan gerbang staging numerik, review,
  suara, render 2K 60 fps. Jalur opsional (P1) mengambil gambar di game
  lewat RCON + Scarpet dan ReplayMod.
- Engine Minecraft dikirim tanpa tekstur Minecraft: tekstur diekstrak
  sendiri dari salinan Minecraft Java Edition milik sendiri dan tetap
  di PC sendiri. Jangan menyebar tekstur/aset game; tanpa lisensi game
  yang sah, pakai tampilan voxel generik saja.
- Instalasi resmi: clone repo lalu `node install.mjs shared` (atau
  `claude`) yang menyalin skill ke folder agent. Di lingkungan ini
  jangan jalankan script instalasi itu; cukup pola di file ini, dan
  bila suatu saat dipakai, clone per proyek dan periksa isinya dulu.
- Durasi kartun 55-70 detik sejalan aturan video pendek user
  (60-90 detik): kunci voice-over dulu, ukur panjangnya, baru set
  durasi render supaya narasi tidak terpotong.

## Hubungan dengan skill lokal

- Mesin rendernya `remotion` + three.js; bandingkan `hyperframes`
  untuk komposisi HTML, `threejs-animatic` untuk animatic 3D, dan
  `caption-styles` untuk gaya caption (skill `captions` di repo ini
  khusus output green-screen/alpha).
- Gaya visual terkait: `cartoon-style`, `chibi-style`, `anime-style`.
  Untuk explainer edukasi bergaya channel viral lihat
  `code-3d-explainer` (termasuk bagian pola repo explainer-video/doorlessai di dalamnya); untuk film pendek naratif lihat `cinecode`.
- Format hook, formula naskah, dan loop performa 7 hari berguna sebagai
  referensi riset format Shorts, termasuk untuk channel edukasi, dengan
  topik dan brand tetap milik sendiri.
- Beda dari `stickman-video` (termasuk bekas free-stickman-video, stickman-studio, stickman-cinematic, stickman-video-director yang sudah digabung ke sana): itu semua figur stickman 2D. Shorts Studio unik di cerita kartun 3D (karakter 2D di dunia 3D) dan Minecraft/voxel dari kode via Remotion+three.js, jadi tetap berdiri sendiri.
