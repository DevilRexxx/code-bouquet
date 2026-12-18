<div align="center">

# 🌸 Code Bouquet

<h3><em>"sending digital flowers that never wilt — built purely out of code."</em></h3>

<p>
  An interactive 3D ASCII-mosaic floral bouquet rendered completely in pure <strong>HTML5 Canvas</strong> &amp; <strong>JavaScript</strong> — zero external 3D libraries, zero image textures. Zoom in to discover every surface woven from its own code tokens: <code>rose()[]</code>, <code>lily()bloom[]</code>, <code>-paper[]</code>, <code>ribbon[]</code>, <code>leaf()[]</code>, <code>1010</code>, and <code>morpho[]</code>.
</p>

<p>
  <img src="https://img.shields.io/badge/ZERO%20BUILD-PURE%20HTML5%20CANVAS-000000?style=for-the-badge&logo=html5" alt="Pure HTML5 Canvas" />
  <img src="https://img.shields.io/badge/3D%20MOSAIC-TEXT%20POINT%20CLOUD-d86d98?style=for-the-badge" alt="3D Mosaic" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-10b981?style=for-the-badge" alt="MIT License" />
</p>

<p>
  <a href="https://devilrexxx.github.io/code-bouquet/"><strong>🌺 Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://devilrexxx.github.io/code-bouquet/?to=you"><strong>💌 Send Personalized Bouquet</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/DevilRexxx/code-bouquet"><strong>Repository</strong></a>
</p>

</div>

---

## ✨ Experience Choreography

1. **Morpho Flight & Particle Assembly (`0.0s – 3.8s`)**: A fluttering Blue Morpho butterfly (`morpho[]`) sweeps across the screen trailing stardust particles that swirl and condense into the two-layer pleated wrapping paper cone, satin ribbon bow, roses, foliage, and Stargazer lilies.
2. **Bouquet Showcase (`3.8s – 6.7s`)**: The assembled bouquet gently sways in full 3D while the live-typed Python procedural source scrolls below with syntax highlighting and a blinking cursor.
3. **Macro Code-Zoom (`6.7s – 12.6s`)**: The camera glides seamlessly into the centerpiece Stargazer lily and adjacent roses, revealing every petal woven out of `lily()bloom[]`, `rose()[]`, and `1010` stamen filaments as the editor jumps straight to `build_rose(...)`.
4. **Return & Interactive Orbit (`12.6s+`)**: Pulls back to the full bouquet with the Morpho perched on the upper-left lily — drag anytime to rotate `360°`, or scroll/pinch to zoom into any petal.

---

## 🧬 Procedural Token Mosaic

Every 3D surface projects onto a ~146-column screen-locked monospace Z-buffer grid with dual directional + rim botanical lighting, interior hole-closing, and single-pass `Uint32Array` `ImageData` glyph compositing for smooth 60 FPS performance:

| Element | Code Token | Procedural Geometry |
| --- | --- | --- |
| **Stargazer Lilies** | `lily()bloom[]` | 6-petal star geometry (3 inner, 3 outer), recurved tips, lime throat, magenta midrib, white margins, papillae freckles |
| **Stamens & Pistil** | `1010` | 6 curved filaments with terracotta-orange anthers + central stigma |
| **Blush & Champagne Roses** | `rose()[]` | 21 golden-angle spiral petals (`GOLDEN`) with edge curl and neighbor occlusion shading |
| **Wrapping Paper** | `-paper[]` / `wrap-` | Dual folded conical sheets (5-corner & 6-corner pleats), inner pleated tissue lining, cinched waist crease, blush top rim |
| **Satin Ribbon & Bow** | `ribbon[]` | Cinched waist band, central knot, puffed loops, and draped ribbon tails |
| **Botanical Foliage** | `leaf()[]` | Inner moss cushion dome + 40 arching emerald-green leaves |
| **Blue Morpho Butterfly** | `morpho[]` | Iridescent cobalt-cyan flapping wings with dark outer border speckles |

---

## 🎮 Controls & URL Customization

Hover or tap the canvas to reveal the translucent toolbar:

- **`↻ Replay`**: Restart the butterfly flight, particle assembly, and macro zoom choreography from `0.0s`.
- **`⏸ / ▶`**: Pause or resume animation & live code typing.
- **`🔍 Zoom`**: Toggle macro close-up inspection on the centerpiece lily and roses.
- **`✉ Share`**: Customize the dedication (`?to=`) and signature (`?by=`) and copy a direct shareable link.
- **Direct Pointer / Touch**: Drag anywhere to orbit `360°`, scroll wheel or pinch to zoom freely.

### Query Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `?to=<message>` | *(empty)* | Displays `for <message>` beside the signature bar |
| `?by=<handle>` | `devilrexxx.dev` | Customizes the divider signature label |
| `?loop=true` | `false` | Automatically restarts the full 16.5s choreography on loop |
| `?t=<seconds>` | `0` | Opens at a specific timestamp (combine with `&pause=true` to freeze a frame) |

Example share link:

```text
https://devilrexxx.github.io/code-bouquet/?to=always%20blooming&loop=true
```

---

## 🚀 Run Locally

No build tools, bundlers, or package installs are required:

```bash
git clone https://github.com/DevilRexxx/code-bouquet.git
cd code-bouquet
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or open `index.html` directly in any modern browser).

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.
