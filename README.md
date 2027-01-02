# agent-skills-video-animation

Animasi & explainer video dari kode: Remotion, HyperFrames, Manim, three.js, stickman.

Kumpulan 30 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (30)

| Skill | Deskripsi |
|---|---|
| [ai-parody-video](skills/ai-parody-video/SKILL.md) | >- |
| [app-ui-mockups](skills/app-ui-mockups/SKILL.md) | >- |
| [cinecode](skills/cinecode/SKILL.md) | Referensi cinecode (sarpstar/cinecode), ide jadi film pendek dari kode. Pakai saat mengubah satu ide/brief menjadi film pendek, explainer, iklan produk, video Y |
| [code-3d-explainer](skills/code-3d-explainer/SKILL.md) | >- |
| [code-game-trailer](skills/code-game-trailer/SKILL.md) | >- |
| [code-path-traced-film](skills/code-path-traced-film/SKILL.md) | >- |
| [code-to-video-previz](skills/code-to-video-previz/SKILL.md) | >- |
| [hyperframes](skills/hyperframes/SKILL.md) | Referensi HyperFrames (heygen-com/hyperframes), framework HTML-ke-video deterministik. Pakai saat membuat video MP4 dari HTML/CSS/JS dengan animasi seekable (GS |
| [kinetic-type-art](skills/kinetic-type-art/SKILL.md) | >- |
| [line-art-animation](skills/line-art-animation/SKILL.md) | Referensi line-art-animation (JDhruv14/line-art-animation), ilustrasi line art hidup. Pakai saat membuat komponen SVG animasi tinta di atas kertas — figur berja |
| [manim](skills/manim/SKILL.md) | Referensi Manim Community Edition (ManimCommunity/manim), mesin animasi Python untuk video penjelasan matematis/teknis presisi ala 3Blue1Brown. Pakai saat menga |
| [maps-and-data-motion](skills/maps-and-data-motion/SKILL.md) | >- |
| [model-split-screen](skills/model-split-screen/SKILL.md) | >- |
| [multi-angle-monologue](skills/multi-angle-monologue/SKILL.md) | >- |
| [parallax-style](skills/parallax-style/SKILL.md) | Animasi 2D berlapis 8 layer full code React + Remotion, siluet monokrom, kamera tracking |
| [pov-pedesaan-walkthrough](skills/pov-pedesaan-walkthrough/SKILL.md) | Skill untuk memproduksi video POV orang pertama yang berjalan lurus menyusuri suasana pedesaan Indonesia untuk Facebook Reels. Gunakan saat membuat konsep, prom |
| [raea](skills/raea/SKILL.md) | Referensi Render Anything Engine (reference saja, engine tidak terpasang) |
| [remotion](skills/remotion/SKILL.md) | Referensi Remotion (remotion-dev/remotion), video programatik dengan React. Pakai saat membuat video/motion graphics sebagai komponen React deterministik, rende |
| [scene-recast-video](skills/scene-recast-video/SKILL.md) | >- |
| [shorts-studio](skills/shorts-studio/SKILL.md) | Referensi Shorts Studio Skills (fahniazz/shorts-studio-skills), Shorts kartun 3D dan Minecraft dari kode. Pakai saat membuat Shorts/TikTok/Reels vertikal berupa |
| [stickman-video](skills/stickman-video/SKILL.md) | >- |
| [threejs](skills/threejs/SKILL.md) | three.js API reference (r188, WebGL + WebGPU/TSL) consolidated from CloudAI-X/threejs-skills: fundamentals, geometry, materials, lighting, textures, animation,  |
| [threejs-animatic](skills/threejs-animatic/SKILL.md) | >- |
| [varg-ads](skills/varg-ads/SKILL.md) | >- |
| [varg-video-prompting](skills/varg-video-prompting/SKILL.md) | >- |
| [video](skills/video/SKILL.md) | When the user wants to create video with AI tools or code, or asks which approach to use (screen recording, AI avatar, generated, or templated) or how to make v |
| [video-animate](skills/video-animate/SKILL.md) | >- |
| [video-project-github](skills/video-project-github/SKILL.md) | >- |
| [video-script](skills/video-script/SKILL.md) | >- |
| [video-skills](skills/video-skills/SKILL.md) | >- |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
