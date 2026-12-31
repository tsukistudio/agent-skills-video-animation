---
name: remotion
description: Referensi Remotion (remotion-dev/remotion), video programatik dengan React. Pakai saat membuat video/motion graphics sebagai komponen React deterministik, render MP4 dari CLI, atau membandingkan jalur React vs HyperFrames HTML.
---

# Remotion (referensi library)

Sumber: https://github.com/remotion-dev/remotion. Dokumentasi: remotion.dev.
Syarat: Node.js 16+ atau Bun 1.0.3+; render memakai headless Chromium.

## Lisensi — baca dulu

Source-available, **bukan** open source MIT. Gratis untuk individu,
organisasi for-profit sampai 3 karyawan, nonprofit, dan masa evaluasi.
Perusahaan for-profit lebih besar wajib Company License berbayar
(Creators per seat / Automators per render dengan minimum bulanan).
Cek `LICENSE.md` di repo sebelum pemakaian komersial; jangan asumsikan gratis.

## Alur dasar

```bash
npx create-video@latest --hello-world   # scaffold proyek
npm run dev                             # Remotion Studio (preview)
npx remotion render MyComp out/video.mp4
```

## Model komposisi

- Video adalah komponen React; frame saat ini dibaca dengan
  `useCurrentFrame()`, nilai diinterpolasi dengan `interpolate()` /
  `spring()` sebagai fungsi murni dari frame — deterministik dan seekable.
- Komposisi didaftarkan di `src/Root.tsx` (id, durasi frame, fps, ukuran);
  props bisa diteruskan saat render untuk varian data-driven.
- Konfigurasi render (codec, concurrency, Chromium) di `remotion.config.ts`.
- Render skala besar: API Node (SSR) atau Remotion Lambda (AWS), perhatikan
  batas ukuran/timeout Lambda.

## Hubungan dengan skill lokal

- `motion-formats` menyebut Remotion 4 sebagai jalur render alternatif.
- Pilih Remotion bila tim/proyek sudah React dan butuh komponen reusable;
  pilih `hyperframes` bila HTML/CSS biasa lebih sederhana atau lisensi
  Apache-2.0 lebih aman. Jangan campur API keduanya dalam satu proyek.
- Repo menerbitkan skill agent resmi (`npx remotion skills add`); di
  lingkungan ini cukup pola file ini, periksa isi skill eksternal dulu
  sebelum menginstallnya.
