---
name: raea
description: Referensi shinyobjectz/raea — Render Anything Engine, engine render video/3D/motion graphics/game yang dioperasikan agent AI, scene ditulis sebagai kode TypeScript (Solid + Three.js) dan dirender di GPU sendiri tanpa browser. REFERENCE SAJA — engine TIDAK terpasang, install script tidak dijalankan, tidak optimal tanpa GPU (VM ini tidak punya GPU). Evaluasi lagi hanya bila ada akses mesin GPU dan approval eksplisit user.
---

# raea (reference)

## Batasan keras — baca dulu

- **Reference skill saja. Engine raea TIDAK terpasang** di mesin ini dan
  tidak boleh dianggap tersedia. Keputusan user 2027-01-01: "Simpan
  sebagai reference skill saja".
- **Install script resmi (`curl -fsSL https://raea.io/install | sh`)
  TIDAK dijalankan** dan tidak boleh dijalankan tanpa approval eksplisit
  baru dari user. Script itu mengunduh binary ±70 MB ke `~/.raea` dan
  secara default memasang skill + hooks + Blender MCP server — pola yang
  selama ini tidak kita jalankan untuk repo mana pun.
- **Tidak optimal tanpa GPU.** Keunggulan raea adalah render GPU,
  sedangkan VM ini tidak punya GPU (x86_64, glibc 2.39 lolos syarat,
  tapi tidak ada `/dev/dri`/NVIDIA). Menurut dokumentasinya, tanpa GPU
  hanya render 2D di CPU dan lebih lambat; ada laporan pihak ketiga
  bahwa di VM headless tanpa GPU, `raea check` berhenti dengan error
  "no graphics chip WebGPU can use". Manfaat utamanya kemungkinan tidak
  kepakai di sini.
- **Evaluasi lagi hanya bila** ada akses mesin GPU (mis. Colab atau
  rental GPU yang disetujui user) **dan** approval eksplisit user untuk
  menjalankan install script / memasang engine. Sampai saat itu, pipeline
  yang dipakai tetap three.js lokal/Colab (`code-3d-explainer`,
  `threejs`), `remotion`, dan `hyperframes`.
- Lisensi **FSL-1.1-ALv2** — source-available, bukan open source murni.
  Boleh dipakai untuk apa saja kecuali membuat produk pesaing; tiap versi
  berubah jadi Apache 2.0 setelah 2 tahun. Untuk produksi konten
  channel utama/brand lain tidak ada masalah lisensi, tapi jangan klaim ini
  open source.
- Proyek masih sangat muda: versi 0.3 rilis 30 Des 2026, rewrite total
  dari 0.2 (proyek lama tidak kompatibel), README-nya sendiri mengakui
  belum stabil terutama di Linux. Jangan jadikan tumpuan produksi.

## Apa itu raea

Repo publik `shinyobjectz/raea` (±10.082 stars, 713 forks, 2.595 commit
saat diperiksa 2027-01-01). Bukan skill markdown biasa, tapi **engine
render video/3D/motion graphics/game yang dioperasikan agent AI**:

- Scene ditulis sebagai kode **TypeScript (Solid + Three.js)**, lalu
  dirender di GPU sendiri **tanpa browser**.
- Di dalam repo ada folder `skills/raea` — skill bawaan yang mengajari
  agent cara memakai CLI-nya — plus dukungan MCP (`raea mcp`).
- Engine gratis, tanpa akun dan tanpa API key untuk render. Versi cloud
  untuk tim ada tapi harus minta akses (kemungkinan berbayar); jangan
  daftar/minta akses tanpa keputusan user.

## Fitur menonjol (klaim upstream)

- **Batch varian dari satu scene**: satu scene bisa dirender jadi banyak
  varian (opening, durasi, rasio 9:16/1:1) dengan frame bersama, jadi
  batch iklan diklaim jauh lebih cepat dari Remotion/HyperFrames.
  Benchmark mereka sendiri di M5 Pro: 12 iklan 36,5 detik vs Remotion
  12 menit — klaim sepihak, belum terverifikasi di mesin kita, dan
  keunggulan ini butuh GPU.
- **Edit video "cut by the words"**: agent memilih kalimat, bukan
  timecode; caption mengikuti.
- **Ray tracing opsional** (bayangan/refleksi realistis) + denoiser Intel
  OIDN bawaan — juga butuh GPU.
- **Komentar langsung di gambar** untuk revisi, dan `raea serve` untuk
  melihat semua versi di browser.

## Workflow upstream (untuk referensi, bukan untuk dijalankan sekarang)

1. Install lewat `curl -fsSL https://raea.io/install | sh` — **tidak
   kita jalankan**, lihat batasan keras di atas.
2. Agent menulis scene sebagai kode TypeScript (Solid + Three.js),
   dipandu skill bawaan `skills/raea` / MCP `raea mcp`.
3. Render di GPU lokal tanpa browser; varian (rasio/durasi/opening)
   dihasilkan dari scene yang sama dengan frame bersama.
4. Revisi lewat komentar di gambar; pratinjau semua versi via
   `raea serve`.

## Posisi terhadap skill yang sudah ada

raea adalah **engine alternatif untuk pekerjaan yang sama**, bukan
kemampuan yang sama sekali baru. Kita sudah punya `remotion`,
`hyperframes`, `threejs`, `code-3d-explainer`, dan `motion-design`.
Nilai tambah raea ada di kecepatan batch varian dan ray tracing — dua-
duanya butuh GPU. Selama tidak ada GPU, tidak ada alasan mengganti
pipeline yang sudah jalan.

## Kapan skill ini boleh diaktifkan

Hanya bila **kedua** syarat terpenuhi:

1. Ada akses mesin GPU yang disetujui user (Colab/rental), dan
2. User memberi approval eksplisit untuk menjalankan install script /
   memasang engine (termasuk hooks dan Blender MCP server bawaannya,
   yang harus ditinjau dulu satu per satu).

Saat itu, mulai dari tes `raea check` di mesin GPU tersebut dan
bandingkan hasil/waktu render dengan pipeline three.js/Remotion yang
sudah ada sebelum memutuskan pindah. Aturan keras lain tetap berlaku:
konten channel utama tidak melenceng dari konsep diorama 3D isometric,
review user sebelum upload, arsip wajib ke Drive muse ai per minggu,
hapus minta approval dulu.
