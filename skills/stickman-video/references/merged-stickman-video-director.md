<!-- Digabung 2026-12-31 dari skill `stickman-video-director` ke `stickman-video` karena redundan. Isi asli di bawah utuh. -->

---
name: stickman-video-director
description: Sutradara video stickman dari naskah/topik jadi video animasi stickman lengkap (voiceover, caption, SFX) untuk YouTube faceless, Shorts, TikTok. 20+ gaya, dua mesin produksi. Gunakan saat user minta video stickman explainer/storytelling.
---

# Stickman Video Director (referensi)

Sumber: https://github.com/doorlessai/stickman-video-director (MIT, ~15 ribu bintang saat dicek 2026-12-28). Ini skill referensi ringkasan; file skill asli ada di repo tersebut di `skills/directing-stickman-videos`. Clone repo aslinya sangat besar (ratusan MB aset), jadi jangan clone penuh tanpa izin user.

## Dua mesin produksi

- **A · Model Engine**: prompt + storyboard dimasukkan ke model video (mis. Google Flow) untuk klip gerak mulus sinematik. Biaya: kredit model video, naik seiring durasi dan re-roll. Cocok untuk konten pendek yang menonjol visual.
- **B · Code Engine**: aset berlapis dibuat lalu dianimasikan dan dirender lokal pakai kode. Karakter konsisten, pacing presisi, tanpa kredit model video. Cocok untuk video panjang dan revisi terarah.

## Alur kerja

1. Terima topik, artikel, tautan, atau naskah jadi.
2. Pilih gaya dan mesin, rasio 16:9 atau 9:16, atur caption, voiceover, musik, SFX.
3. Beri outline cerita, rencana audio, dan storyboard. Tunggu persetujuan user.
4. Model Engine: beri prompt generate per adegan yang mandiri; mulai dari tes resolusi rendah; klip hasil generate adalah bahan mentah, potong/gabung di edit.
5. Code Engine: buat preview 20 detik pertama dengan audio; setelah disetujui, siapkan aset, tulis kode animasi, render lokal penuh.
6. Revisi terarah: ubah bagian yang diminta saja, pertahankan yang sudah disetujui.
7. Terakhir buat thumbnail, judul, dan deskripsi (publishing kit).

## Gaya yang tersedia (20)

Model Engine: A1 Classic Black & White, A2 Modern Pop, A3 Prehistoric Cave, A4 Cozy Storytelling, A5 Historical Cartoon, A6 Amber Noir, A7 Rubber Hose, A8 Studio Ghibli, A9 Voxel Sandbox, A10 Paper Stop Motion.
Code Engine: B1 Minimal Line Art, B2 Colorful Hand-Drawn, B3 Retro TV, B4 Survival Thriller, B5 Avatar Explainer, B6 Meme Story, B7 Pixel Theater, B8 Greek Mythology, B9 Whiteboard, B10 Slice of Life.

Catatan: gaya meniru studio/franchise tertentu (mis. A8) pakai hati-hati soal merek; tawarkan gaya generik setara bila untuk komersial. Repo memuat sponsor API berbayar; jangan daftar/bayar tanpa persetujuan user. Untuk user ini, Model Engine praktiknya lewat Google Flow dengan kredit yang sudah ada; Code Engine tanpa kredit.
