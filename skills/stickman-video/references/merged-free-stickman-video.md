<!-- Digabung 2026-12-31 dari skill `free-stickman-video` ke `stickman-video` karena redundan. Isi asli di bawah utuh. -->

---
name: free-stickman-video
description: Mesin animasi stickman 2D programatik dari kode (rig forward-kinematics, props SVG, background prosedural, gerak kamera GSAP, render headless deterministik) untuk video explainer/storytelling. Gunakan saat membangun video stickman 2D/2.5D dari kode tanpa model video.
---

# Free Stickman 2D Video (referensi)

Sumber: https://github.com/i-amraj/free_stick_man_video_skill (MIT). Skill referensi ringkasan; repo aslinya berisi 22+ skill di `.agents/skills/`, harness produksi Python, dan proyek contoh. Jangan jalankan `harness.py` atau script bundle dari repo tanpa membaca isinya dan izin user.

## Komponen inti

- **Rig forward kinematics**: rotasi sendi anak berbasis sudut (`translate(joint)` lalu `rotate(angle)`), anggota badan tidak lepas. 5 bentuk kepala (square, pointed, oval, chubby, round), jenggot/kumis, viseme lip-sync (AA, EE, OO, MBP, FV), pakaian (jas, dasi, topi, mahkota, sneakers), siklus siap pakai: jalan, lari, jongkok, lompat, dansa, kaget, facepalm.
- **~35 props SVG**: peti harta (tutup beranimasi), koin emas, peti kayu, tong, meja, kursi, pedang, perisai, obor, kaca pembesar, uang kertas, papan bukti.
- **Background prosedural 100% SVG**: dungeon batu, interior kayu, gang batu dengan lampu jalan, etalase musim dingin. Tanpa file gambar.
- **Hukum gerak kamera kontinu**: kamera selalu bergerak halus di setiap detik, punch-in zoom 1.35–1.75x pada momen plot twist, parallax 2.5D tiga lapis (bg, mid, actors).
- **Audio**: auto-ducking -14 LUFS, caption karaoke per kata dengan highlight emas, zona aman caption.
- **Render headless deterministik**: capture frame via Playwright `window.seekToTime(t)` + FFmpeg, tanpa frame hilang/desync.

## Registry skill di repo

Inti: character-animation, procedural-backgrounds, gsap-motion, make-2d-video, new-video, video-styles, video-sound, render-video, captions-overlay.
Gerak sinematik: motion-doctrine, cut-the-curve, seam-craft, oversized-cursor.
Lanjutan: faceless-shorts, ai-video-editor, threejs-scenes, ui-ux-pro-max, remotion-video, hyperframes.

## Alur pakai di sini

1. Naskah dipecah per beat ~3 detik jadi storyboard.
2. Kunci gaya visual (stroke stickman konsisten, palet terbatas).
3. Bangun adegan SVG berlapis, animasikan rig FK + kamera kontinu (GSAP atau setara).
4. Voiceover + SFX + caption karaoke, ducking audio.
5. Render frame deterministik lalu rakit FFmpeg; QC sebelum kirim.

Batasan: hasil akhir bergantung implementasi kode kita; repo ini referensi pola, bukan mesin yang sudah terpasang.
