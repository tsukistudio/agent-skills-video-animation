# agent-skills-video-animation

Animasi & explainer video dari kode: Remotion, HyperFrames, Manim, three.js, stickman.

Kumpulan 27 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (27)

| Skill | Deskripsi |
|---|---|
| [ai-parody-video](skills/ai-parody-video/SKILL.md) | Plan and make a short AI parody video: a known movie scene, TV format or news shot with one wrong element, 10 to 45 seconds, built to be shared. Gives the joke structure, six formats measured on clips |
| [app-ui-mockups](skills/app-ui-mockups/SKILL.md) | Ten animated UI mockups for product, launch and dev-tool videos, rebuilt as HTML instead of screen recordings: phone message thread, team chat channel, coding-agent terminal session, terminal command  |
| [cinecode](skills/cinecode/SKILL.md) | Referensi cinecode (sarpstar/cinecode), ide jadi film pendek dari kode. Pakai saat mengubah satu ide/brief menjadi film pendek, explainer, iklan produk, video YouTube panjang, atau musik video yang se |
| [code-3d-explainer](skills/code-3d-explainer/SKILL.md) | Make a 3D explainer video of something you cannot film (a cell, an atom, a virus, a protein, an engine, a reactor, a black hole, a maths idea) entirely in code: a sourced fact sheet checked by a fresh |
| [code-game-trailer](skills/code-game-trailer/SKILL.md) | Turn a browser game or three.js / WebGL scene an agent built into a cinematic trailer MP4: a virtual clock injected before the page's scripts makes every frame exact at 30 or 60 fps, a director JSON s |
| [code-path-traced-film](skills/code-path-traced-film/SKILL.md) | Make a short animated film in which everything is code the agent writes, including the renderer: a path tracer in one WebGL2 shader (no Blender, no three.js, no meshes, no textures), characters and pr |
| [code-to-video-previz](skills/code-to-video-previz/SKILL.md) | Prototype a video in code with an agent. Decides if a shot needs a 3D prototype at all and which tool fits (Three.js, Blender, a phone act-out, storyboards, Remotion, Cinema 4D, Unreal), stages geomet |
| [hyperframes](skills/hyperframes/SKILL.md) | Referensi HyperFrames (heygen-com/hyperframes), framework HTML-ke-video deterministik. Pakai saat membuat video MP4 dari HTML/CSS/JS dengan animasi seekable (GSAP, Anime.js, Three.js, Lottie), caption |
| [kinetic-type-art](skills/kinetic-type-art/SKILL.md) | Seventeen art-directed kinetic typography templates with exact presets: typeface strobe (one word through nine faces), one-word-per-beat slams, word corridor tunnel, perspective photo wall, type speci |
| [line-art-animation](skills/line-art-animation/SKILL.md) | Referensi line-art-animation (JDhruv14/line-art-animation), ilustrasi line art hidup. Pakai saat membuat komponen SVG animasi tinta di atas kertas — figur berjalan/naik kendaraan/bereaksi, adegan sikl |
| [manim](skills/manim/SKILL.md) | Referensi Manim Community Edition (ManimCommunity/manim), mesin animasi Python untuk video penjelasan matematis/teknis presisi ala 3Blue1Brown. Pakai saat menganimasikan rumus, grafik, diagram, dan tr |
| [maps-and-data-motion](skills/maps-and-data-motion/SKILL.md) | Eight map and data animations with exact presets: globe-to-country dive, satellite flyover between two places, vector route map, watercolor travel route, self-drawing bar and line chart, count-up stat |
| [model-split-screen](skills/model-split-screen/SKILL.md) | Make the "same prompt, two models" comparison video that every model launch produces (Claude Fable 5.2 vs Opus 5.5, Seedance vs Kling, Eevee vs Cycles): run one prompt twice under the same rules, log  |
| [multi-angle-monologue](skills/multi-angle-monologue/SKILL.md) | Make a one-minute character monologue that plays like a filmed scene: one base still, three more camera angles of the same moment, one voice track with acting tags, the audio cut into parts under 15 s |
| [pov-pedesaan-walkthrough](skills/pov-pedesaan-walkthrough/SKILL.md) | Skill untuk memproduksi video POV orang pertama yang berjalan lurus menyusuri suasana pedesaan Indonesia untuk Facebook Reels. Gunakan saat membuat konsep, prompt gambar referensi, prompt video, atau  |
| [remotion](skills/remotion/SKILL.md) | Referensi Remotion (remotion-dev/remotion), video programatik dengan React. Pakai saat membuat video/motion graphics sebagai komponen React deterministik, render MP4 dari CLI, atau membandingkan jalur |
| [scene-recast-video](skills/scene-recast-video/SKILL.md) | Remake a known scene with a new cast: give a video model a short reference clip (a film scene, a dance, a fight, a news shot, a meme) plus photos of your own characters and a "replace, keep, never" pr |
| [shorts-studio](skills/shorts-studio/SKILL.md) | Referensi Shorts Studio Skills (fahniazz/shorts-studio-skills), Shorts kartun 3D dan Minecraft dari kode. Pakai saat membuat Shorts/TikTok/Reels vertikal berupa cerita kartun 3D, cerita Minecraft, cap |
| [stickman-video](skills/stickman-video/SKILL.md) | Make a viral stickman video in code, with no video model: a jointed SVG stick figure (round head, two-bone arms and legs with fixed bone lengths, poses written as joint angles) acts out a survival-cho |
| [storyboard-asmr-unboxing](skills/storyboard-asmr-unboxing/SKILL.md) | Remake a viral hands-only ASMR unboxing ad from a storyboard sheet prompt. Keep the prompt structure; change only what the user asks for (subject, product, text). Use when the user asks for an ASMR un |
| [threejs-animatic](skills/threejs-animatic/SKILL.md) | Build a three.js animatic ("animatronic", 3D previz, blockout) of a multi-shot video: every storyboard shot becomes a schematic 3D scene drawn in code, with jointed mannequins and poses, master sets i |
| [varg-previz](skills/varg-previz/SKILL.md) | Plan and pre-visualise any multi-shot AI video before spending credits on varg - music videos, ads and product promos, UGC-style spots, trailers, short films, explainers. Collect film references into  |
| [video](skills/video/SKILL.md) | When the user wants to create video with AI tools or code, or asks which approach to use (screen recording, AI avatar, generated, or templated) or how to make videos repeatably: product demos, AI gene |
| [video-animate](skills/video-animate/SKILL.md) | Animate a video once the previz, characters, moodboard, script and sound exist. Decide per element whether code, AI video or both makes it, pick Seedance 2.5 or another model per shot, run a cheap 480 |
| [video-project-github](skills/video-project-github/SKILL.md) | Keep an AI video project, or any agent-built project, in a private GitHub repo, even when the person has never used git. The agent does everything: creates the private repo, keeps keys out, saves a ve |
| [video-script](skills/video-script/SKILL.md) | Write the script for any video before anything is generated: what is said, shown and heard in every beat, sized to the clock and the video model. A brief and a facts file in; one script table out (tim |
| [video-skills](skills/video-skills/SKILL.md) | Finds the right agent skill for an AI video, image, voice or music job on varg how to (varg.ai/how-to, 2,000+ checked skills and tutorials: UGC ads, product videos, music videos, captions, talking ava |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
