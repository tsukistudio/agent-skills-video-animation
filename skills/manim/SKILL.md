---
name: manim
description: Referensi Manim Community Edition (ManimCommunity/manim), mesin animasi Python untuk video penjelasan matematis/teknis presisi ala 3Blue1Brown. Pakai saat menganimasikan rumus, grafik, diagram, dan transformasi bentuk secara programatik.
---

# Manim Community Edition (referensi library)

Sumber: https://github.com/ManimCommunity/manim (MIT).
Dokumentasi: https://docs.manim.community/
Ini ManimCE komunitas, **bukan** ManimGL milik 3Blue1Brown — API dan
instruksi install keduanya tidak kompatibel. Selalu pakai ManimCE kecuali
mereproduksi video 3Blue1Brown persis.

## Install per proyek

Dependensi sistem dulu (Cairo, Pango, LaTeX untuk rumus, compiler C di
Linux), ikuti halaman instalasi docs sesuai OS. Lalu di venv terisolasi:

```bash
pip install manim
# atau dengan uv:
uv add manim
```

Jangan install global / paket berat tanpa perlu; coba dulu di lingkungan
Jupyter online (try.manim.community) atau Colab untuk eksplorasi.

## Pola dasar

```python
from manim import *

class SquareToCircle(Scene):
    def construct(self):
        square = Square()
        circle = Circle().set_fill(PINK, opacity=0.5)
        self.play(Create(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```

```bash
manim -p -ql example.py SquareToCircle   # preview kualitas rendah, cepat
manim -qh example.py SquareToCircle      # render kualitas tinggi
```

Flag berguna: `-ql/-qm/-qh` kualitas, `-s` frame terakhir saja,
`-n <awal>,<akhir>` rentang animasi, `--format=gif` output GIF.
Di Jupyter tersedia magic `%%manim`.

## Kegunaan

- Tiga blok bangunan: Mobjects (Circle, Text, MathTex, Axes), Scene
  (subclass dengan `construct()`), Animation (`Create`, `Transform`,
  `FadeIn`, `Write`) yang dimainkan lewat `self.play(...)`.
- Cocok untuk explainer lingkungan/energi yang butuh diagram presisi:
  aliran air, grafik, panah gaya, transformasi bentuk bertahap.
- Untuk video vertikal, atur resolusi/aspect di config (`config.pixel_width`,
  `config.pixel_height`, `config.frame_rate`) sebelum render final, dan
  render draft `-ql` dulu untuk cek timing sebelum kualitas tinggi.
