<!-- Digabung 2026-12-31 dari skill `stickman-cinematic` ke `stickman-video` karena redundan. Isi asli di bawah utuh. -->

---
name: stickman-cinematic
description: Film cerita stickman sinematik MP4 dari kode dengan voiceover AI gratis (Kokoro, tanpa ElevenLabs/API key), storyboard preview untuk persetujuan, SFX dan musik. Gunakan saat user minta video cerita stickman dengan narasi.
---

# Stickman Cinematic + Free Voiceover (referensi)

Sumber: https://github.com/krishnagoswami52/stickman-skill (MIT; SFX Kenney CC0; suara Kokoro-82M Apache-2.0 via kokoro-onnx). Skill referensi ringkasan; skill asli ada di `skills/stickman` repo tersebut. Jangan unduh/jalankan zip atau script-nya tanpa membaca dan izin user.

## Alur

1. Dari topik: beri daftar ide cerita bernomor sesuai durasi, user pilih.
2. Storyboard per adegan dengan gambar preview; tunggu persetujuan sebelum render.
3. Tanyakan yang belum jelas: 2D atau 3D (gaya datar sama, 3D menambah gerak kamera), durasi, voiceover, SFX, musik, storyboard dulu atau langsung.
4. Voiceover gratis Kokoro: naskah dari user atau dituliskan; film dipotong mengikuti timing suara; hasil suara juga diberikan sebagai `vo.mp3`. MP3 suara sendiri (mis. ElevenLabs) juga bisa, film dipotong ke audio itu tanpa SRT.
5. Musik: pakai trek dari user, atau bed musik lembut dibuat dari kode.
6. Selesai: MP4 + ide judul dan prompt thumbnail.

## Suara Kokoro

54 suara. Favorit repo: `am_michael` (pria US hangat, default), `bm_george` (pria UK tenang), `bm_fable` (dongeng lembut), `am_onyx` (gelap/tegang), `af_heart` (wanita US terkuat), `bf_emma` (wanita UK jernih). Bisa blend dua suara, mis. `am_michael:0.6+bm_george:0.4`. Ada suara Hindi. Untuk Bahasa Indonesia, uji dulu sampel pendek dan minta user dengarkan; nama yang salah ucap diperbaiki dengan ejaan fonetik di naskah.

## Kebutuhan teknis (repo asli)

Python, ffmpeg, Chromium via Playwright, numpy, scipy, Pillow; rute 3D tambah Node. Voiceover memasang paket `kokoro-onnx` (Python 3.10–3.13) dan mengunduh model ~350 MB sekali, sesudah itu offline. Render ~4 menit untuk 30 detik 2D di 2 core; proses yang berhenti bisa dilanjutkan. Audio tidak bisa didengar agent: ukur, lalu minta user dengarkan dan minta revisi.
