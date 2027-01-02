---
name: parallax-style
description: Konsep video Parallax Style — animasi 2D berlapis (layer depan/tengah/belakang bergerak beda kecepatan saat kamera geser/zoom) yang terasa dalam seperti 3D, render full code React + Remotion. Referensi dari postingan Threads @elmabilkisti_ (skill buatan sendiri Claude x ChatGPT, masih beta). Untuk channel LAIN yang belum ditentukan — BUKAN untuk channel utama, yang konsepnya tetap diorama 3D isometric dan tidak boleh melenceng.
---

# parallax-style

## Batasan keras — baca dulu

- **Bukan untuk channel utama.** Konten channel utama tetap konsep diorama 3D
  isometric (`tsuki-studio-konsep-diorama-3d-isometric.md`). User menegaskan
  2027-01-01: "yg konten kita jgn melenceng konsep". Skill ini hanya untuk
  case channel lain yang belum ditentukan; jangan terapkan ke channel utama atau
  brand lain tanpa keputusan eksplisit baru dari user.
- Sumber konsep adalah postingan publik @elmabilkisti_ di Threads
  (31 Des 2026): "Animasi ini namanya Parallax Style, skill lain yg kubuat
  pake Claude x ChatGPT dan masih tahap pengembangan (Beta)... full code
  Render (React + Remotion) dan juga bisa lewat hp doang". Skill aslinya
  tidak dibagikan publik (pembuat menawarkan commission/kelas/trade), jadi
  skill ini adalah **rekonstruksi prinsipnya dari teknik parallax yang
  umum**, bukan salinan skill dia. Jangan klaim ini skill aslinya.
- Lisensi Remotion: source-available, gratis untuk individu dan perusahaan
  for-profit sampai 3 karyawan; lebih besar wajib Company License berbayar.
  Detail di skill `remotion`. Jangan asumsikan gratis untuk skala komersial.

## Analisa konsep

### Prinsip inti

Satu scene digambar sebagai **lapisan-lapisan datar (2.5D)** yang ditumpuk
dari belakang ke depan. Kamera virtual bergerak (geser horizontal/vertikal,
zoom in/out, kadang tilt ringan). Tiap layer digeser dengan faktor berbeda
sebanding "kedalaman" semunya:

- Layer jauh (langit, gunung, kota jauh): faktor gerak kecil, misalnya
  0,1–0,3× gerak kamera. Bergerak lambat, terasa jauh.
- Layer tengah (bangunan, pohon, jalan): faktor 0,5–0,8×.
- Layer depan (siluet pagar, daun, foreground blur): faktor 1,2–2×.
  Bergerak paling cepat, memberi rasa kamera melewati benda dekat.
- Subjek/karakter biasanya di faktor 1,0× (titik acuan kamera).

Selisih kecepatan antar-layer itulah yang dibaca otak sebagai kedalaman.
Ditambah tiga penguat murah: **atmospheric perspective** (layer jauh lebih
pucat/berkabut), **blur foreground** (layer paling depan sedikit blur),
dan **skala** (layer depan elemennya lebih besar). Tanpa tiga ini parallax
terasa seperti kertas geser; dengan ini terasa sinematik.

### Struktur layer standar (scene luar ruang)

1. Langit / gradien + matahari/bulan + awan jauh (paling lambat).
2. Siluet jauh: gunung, skyline, hutan jauh (pucat, kontras rendah).
3. Midground: bangunan/pohon utama, tempat subjek beraksi.
4. Subjek + props yang berinteraksi dengannya.
5. Foreground: siluet gelap di tepi bawah/samping (rumput, pagar, ranting),
   sedikit blur, bergerak paling cepat. Ini layer yang paling menjual efek.

Scene dalam ruang sama polanya: dinding jauh + jendela → furnitur tengah →
subjek → tepi meja/tirai foreground blur.

### Kamera

- Gerak kamera adalah **satu-satunya mesin animasinya**: pan pelan,
  dolly/zoom in ke subjek, tracking mengikuti subjek jalan, atau kombinasi
  pan + zoom (Ken Burns versi berlapis). Kamera diam = parallax mati,
  scene kembali jadi gambar datar.
- Gerak harus **halus dan terus-menerus** (easing panjang, tanpa hentakan),
  karena mata membaca kedalaman dari aliran gerak yang stabil. Cut keras
  antar-scene boleh, tapi di dalam scene jangan berhenti total kecuali
  beat dramatis yang disengaja.
- Subjek boleh animasi sederhana (jalan di tempat, melambai, ekspresi)
  tapi beban visual utama ditanggung kamera + layer, bukan akting subjek.
  Ini kebalikan dari stickman-acting yang dulu ditolak user di channel utama.

### Aset

- Tiap layer adalah **satu gambar transparan** (PNG/WebP alpha) atau
  vektor SVG/React component. Aset digenerate per layer dengan prompt yang
  menyebut posisinya ("foreground silhouette, transparent background")
  atau digambar sebagai bentuk vektor prosedural.
- Layer harus **lebih lebar dari frame** (minimal 1,3–1,5× lebar frame
  untuk layer depan) supaya saat digeser tidak muncul tepi kosong.
  Ini kesalahan paling umum: layer pas frame, digeser sedikit langsung
  bolong di sisi.
- Gaya antar-layer wajib satu bahasa visual (palet, garis, tingkat detail).
  Campur gaya = kolase, bukan kedalaman.
- Karakter/subjek butuh konsistensi antar-scene: pakai reference image yang
  sama, atau subjek digambar vektor prosedural supaya identik di semua scene.

### Pipeline React + Remotion

Kenapa Remotion cocok: video adalah komponen React, posisi tiap layer
adalah fungsi murni dari frame (`useCurrentFrame` + `interpolate`/`spring`),
jadi gerak kamera deterministik, seekable, dan bisa di-preview per frame
tanpa render penuh. Pola dasarnya:

```tsx
const frame = useCurrentFrame();
// kamera: pan 0 → -300px selama scene, easing halus
const camX = interpolate(frame, [0, durationInFrames], [0, -300],
  { easing: Easing.inOut(Easing.cubic) });
// tiap layer digeser camX * faktor kedalamannya
<Layer src="sky.png"    x={camX * 0.15} />
<Layer src="mountain.png" x={camX * 0.35} />
<Layer src="mid.png"    x={camX * 0.7} />
<Layer src="subject.png" x={camX * 1.0} />
<Layer src="fg.png"     x={camX * 1.6} blur={4} />
```

Zoom diperlakukan sama: skala tiap layer = `1 + zoom * faktor`, layer
depan membesar lebih cepat. Scene disusun sebagai `<Sequence>` berurutan,
teks/karaoke subtitle adalah layer paling atas yang tidak ikut parallax
(faktor 0, menempel ke frame).

Render: `npx remotion render` ke MP4, headless Chromium. Karena asetnya
gambar datar, render jauh lebih ringan daripada scene 3D per frame —
inilah kenapa pembuatnya bisa bilang "bisa lewat hp doang": yang berat
adalah generate aset layer-nya, bukan render-nya.

### Kekuatan

- **Rasa sinematik murah**: kedalaman dan gerak kamera meyakinkan tanpa
  model 3D, rigging, atau render GPU berat.
- **Kuat di storytelling dan mood**: perjalanan, kenangan, dongeng, sejarah,
  lirik lagu, puisi visual — scene mengalir seperti kamera film.
- **Produksi cepat dan konsisten**: aset per layer bisa digenerate massal,
  gaya dikunci lewat prompt/palet, render deterministik.
- **Hook visual kuat di feed**: gerak berlapis langsung terbaca di
  thumbnail bergerak; postingan referensi dapat 143 likes dari 43 follower.
- Subjek tidak perlu akting rumit; kamera yang bekerja.

### Kelemahan

- **Lemah menjelaskan tahapan teknis**: tidak bisa x-ray, tidak bisa
  membangun elemen satu-satu di satu plot, tidak ada checklist yang
  menempel ke objek — persis alasan konsep ini tidak menggantikan diorama
  channel utama. Parallax menunjukkan suasana, bukan cara kerja.
- **Interaksi subjek–lingkungan terbatas**: subjek tidak bisa benar-benar
  memegang, menggali, atau memutar benda di layer lain tanpa terlihat
  tempelan. Aksi kompleks harus diakali cut atau ganti scene.
- **Risiko "kertas geser"**: faktor gerak terlalu mirip, layer kurang
  lebar, atau gaya antar-layer beda = efek runtuh jadi kolase datar.
- **Aset adalah bottleneck kualitas**: satu layer generik/AI-slop merusak
  seluruh scene; konsistensi karakter antar-scene harus dijaga manual.
- Kamera tidak boleh diam lama; format yang butuh jeda baca panjang
  (tabel, daftar) tidak cocok.

### Niche yang cocok (untuk channel lain)

- Dongeng/cerita rakyat dan fabel (Timun Emas dan sejenisnya — proyek yang
  sudah pernah direncanakan user, format ini lebih terkontrol daripada
  AI video generation per scene).
- Sejarah lokal, biografi singkat, "dulu vs sekarang" satu tempat.
- Lirik lagu, puisi, quotes dengan latar mengalir.
- Edukasi naratif (bukan teknis): perjalanan air dari gunung ke laut,
  hidup seekor lebah — yang alurnya perjalanan, bukan tahapan konstruksi.
- Promo/storytelling brand yang menjual suasana, bukan spesifikasi.
Tidak cocok: tutorial teknis bertahap, perbandingan spesifikasi, konten
yang butuh diagram/x-ray — itu wilayah diorama.

## Workflow implementasi (pakai tool kita)

Rantai lengkapnya ada di `neuron-orchestrator` rantai 6. Ringkasnya:

1. **Script + storyboard per scene.** Tiap scene = satu "shot" kamera:
   tentukan gerak kamera (pan/zoom/tracking), durasi, dan layer apa saja.
   Cek keluar: daftar scene final, tiap scene punya satu gerak kamera jelas.
2. **Voice dulu, ukur durasi** (skill `spoken-audio`), durasi scene
   mengikuti narasi utuh, tidak ada kalimat terpotong. Voice dipilih sesuai
   channel barunya, jangan asal pakai voice channel utama/Kunti.
3. **Generate aset layer per scene** (skill `imagegen`): prompt per layer
   menyebut posisi kedalaman, background transparan untuk layer selain
   langit, gaya/palet dikunci sama di semua layer dan scene, layer lebih
   lebar dari frame. Karakter pakai reference yang sama.
   Cek keluar: tiap layer dicek mata — alpha bersih, gaya konsisten,
   tidak ada elemen nyasar dari layer lain.
4. **Susun komposisi Remotion** (skill `remotion` + prinsip
   `motion-design`): faktor kedalaman per layer, kamera easing panjang,
   atmospheric perspective + blur foreground, subtitle menempel frame.
   Preview still di awal/tengah/akhir tiap scene sebelum render penuh.
5. **Musik + efek sound prosedural** pelan di bawah narasi, whoosh sangat
   pelan mengikuti gerak kamera bila perlu.
6. **Gate `anti-slop`** sebelum deliver: layer tidak generik, gaya satu
   bahasa, tidak ada tepi bolong, copy manusiawi.
7. **Review user sebelum upload**, sama seperti aturan channel mana pun.
   Channel tujuan, nama, dan niche diputuskan user dulu — skill ini tidak
   menentukan channel-nya.

## Adaptasi lokal

- Standar user tetap berlaku: preview sebelum render penuh, narasi tidak
  dipotong, copy tidak terdengar AI, hapus minta approval, broad
  delegation bukan izin belanja (termasuk lisensi Remotion berbayar dan
  API generate gambar berbayar).
- Render lokal VM cukup untuk aset datar; Colab GPU tidak diperlukan
  kecuali asetnya sangat besar. Estimasi waktu tetap disampaikan di depan.
- Kalau channel lain itu akhirnya dongeng/cerita: konsistensi karakter
  adalah cek keluar terpenting, lebih penting daripada jumlah layer.

## Temuan mendalam (dari komentar pembuat, 2027-01)

- **8 layer total** foreground+background, hybrid: layer sederhana dipisah
  otomatis, layer dalam yang butuh depth-of-field presisi dikerjakan manual.
- **Full code, bukan gambar AI**: semua gambar dibuat pakai code (React +
  Remotion); render ulang di frame yang sama hasilnya konsisten persis,
  revisi cukup ubah parameter.
- **1 timing gerak universal** untuk semua objek (hewan/orang/environment),
  terbukti bisa dipakai walau dunia animasinya beda. Awalnya per objek,
  disederhanakan.
- Revisi lewat **stills dulu** (3x revisi stills, sekali trial render);
  render cloud dari HP untuk 30 detik makan 15-20 menit.
- Frame landscape sinematik (~2,2:1) letterbox hitam di canvas vertikal;
  palet monokrom teal satu hue: makin jauh makin pucat berkabut, makin
  dekat makin hitam, glow terang di belakang subjek, siluet hitam rim
  putih tipis. Tanpa warna aksen kedua.
- Subjek tertangkap tengah langkah (siklus jalan), kamera tracking/pan
  pelan tidak pernah berhenti total, gerak mikro daun/kabut/partikel.
- Subtitle satu baris serif putih kecil di pita tanah, tanpa karaoke/kotak;
  satu kalimat sastra = satu shot, pacing dongeng lambat.
- Faktor layer acuan: 0,15 / 0,35 / 0,7 / 1,0 / 1,6; aset layer lebar
  minimal 1,4x frame.
