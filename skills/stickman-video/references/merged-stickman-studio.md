<!-- Digabung 2026-12-31 dari skill `stickman-studio` ke `stickman-video` karena redundan. Isi asli di bawah utuh. -->

---
name: stickman-studio
description: Referensi aplikasi desktop Stickman Studio (editor video stickman offline untuk Windows, gratis, tanpa API key) untuk explainer reels/Shorts dari teks. Gunakan saat user bertanya/mau memakai aplikasi ini, atau sebagai pola alur produksi stickman offline.
---

# Stickman Studio (referensi aplikasi)

Sumber: https://github.com/atharv01h/Stickman-Studio (MIT). Ini aplikasi desktop Windows, bukan skill agent; tidak terpasang di VM ini. Installer Windows x64 ~116 MiB, tidak ditandatangani (unsigned) — verifikasi SHA-256 terhadap SHA256SUMS.txt sebelum menjalankan, berhenti bila beda. Setup butuh internet untuk unduh komponen; sesudah itu offline tanpa akun/API key.

## Cara kerja aplikasi

1. Pilih mode **Moving** (karakter jalan/lari/gesture, kamera mengikuti) atau **Illustrated/CIS** (explainer berlapis, keyframe props/teks/kamera).
2. Isi topik/hook dan naskah narasi (tulis sendiri atau auto-generate), pilih suara (Kokoro lokal, SAPI Windows, atau Piper), rasio 9:16 / 16:9 / 1:1.
3. Fast Preview untuk cek pacing, storyboard untuk atur aksi per adegan, timeline 13 track, Scene Copilot untuk edit kecil berbahasa alami.
4. Generate Video: ekspor MP4 720p/1080p H.264 + AAC, caption word-highlight, opsi file .srt, watermark brand kit, antrean batch.

Profil install: Recommended (~252 MB, FFmpeg + Kokoro INT8 + MiniLM), Lightweight (~114 MB, suara SAPI), Advanced (~333 MB, Kokoro FP16 + Piper), App Only. AI lokal opsional via llama.cpp (Qwen2.5 0.5B / Qwen3 1.7B / 4B) diunduh terpisah. Syarat: Windows 10/11 64-bit, RAM 8 GB disarankan (4 GB pakai Lightweight 720p), CPU cukup.

Dari source (Windows): Python 3.11+, lalu setup/health-check/run batch bawaan repo; CLI `python main.py --smoke-check`, `--diagnostic-json`, `--batch queue.json`. Jangan jalankan script .bat/.ps1 dari repo di mesin user tanpa izin dan verifikasi checksum.

Relevansi buat kita: pola alurnya (naskah → storyboard → preview cepat → render) sama dengan alur produksi stickman dari kode; aplikasi ini pilihan kalau user mau editor visual di PC Windows-nya sendiri.
