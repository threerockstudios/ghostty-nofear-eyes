<div align="center">

<img src="previews/hero.png" alt="cowsay-eyes-red" width="680">

# ghostty-nofear-eyes

Animated cursor-tracking eye shaders for [Ghostty 1.3+](https://ghostty.org/), inspired by `cowsay -f eyes` and 90s NO FEAR decals. They follow your cursor smoothly, blink on their own, and adapt to dark and light themes.

</div>

## Demo

https://github.com/user-attachments/assets/adc85d77-8613-4732-ae28-1ccc3c94fae6

<p align="center">
  <sub>Try all 8 eyes live in your browser at <a href="https://www.threerockstudios.com/nofear">threerockstudios.com/nofear</a>.</sub>
</p>

## Contents

- [Visual Gallery](#visual-gallery)
- [Quick Install](#quick-install) · [macOS App](#macos-app) · [Manual](#manual)
- [Inspiration](#inspiration)
- [Credits](#credits)

## Visual Gallery

> [!NOTE]
> GIFs are limited to 256 colors — open **static png** for full Retina quality.

### 1. [`cowsay-eyes`](shaders/cowsay-eyes.glsl) · [static png](previews/cowsay-eyes.png)

> Classic `eyes.cow` silhouette with teal irises.

![cowsay-eyes](previews/cowsay-eyes.gif)

### 2. [`cowsay-eyes-red`](shaders/cowsay-eyes-red.glsl) · [static png](previews/cowsay-eyes-red.png)

> Classic `eyes.cow` silhouette with red irises.

![cowsay-eyes-red](previews/cowsay-eyes-red.gif)

### 3. [`cowsay-eyes-nofear`](shaders/cowsay-eyes-nofear.glsl) · [static png](previews/cowsay-eyes-nofear.png)

> Classic `eyes.cow` silhouette with red irises and obsidian-black NO FEAR brows.

![cowsay-eyes-nofear](previews/cowsay-eyes-nofear.gif)

### 4. [`nofear-twin`](shaders/nofear-twin.glsl) · [static png](previews/nofear-twin.png)

> Symmetric V-angled 90s NO FEAR brush-ink eyes.

![nofear-twin](previews/nofear-twin.gif)

### 5. [`nofear-perspective`](shaders/nofear-perspective.glsl) · [static png](previews/nofear-perspective.png)

> 3/4 perspective NO FEAR eyes with a sweeping horn-hook brow.

![nofear-perspective](previews/nofear-perspective.gif)

### 6. [`nofear-perspective-right`](shaders/nofear-perspective-right.glsl) · [static png](previews/nofear-perspective-right.png)

> Right-dominant 3/4 perspective NO FEAR eyes with a sweeping outer-right horn-hook brow.

![nofear-perspective-right](previews/nofear-perspective-right.gif)

### 7. [`nofear-cocked`](shaders/nofear-cocked.glsl) · [static png](previews/nofear-cocked.png)

> Asymmetric cocked-eyebrow NO FEAR eyes.

![nofear-cocked](previews/nofear-cocked.gif)

### 8. [`cowsay-eyes-ascii`](shaders/cowsay-eyes-ascii.glsl) · [static png](previews/cowsay-eyes-ascii.png)

> Classic `cowsay -f eyes` 48×9 ASCII art with analytical Retina monospace glyphs in CRT phosphor green.

![cowsay-eyes-ascii](previews/cowsay-eyes-ascii.gif)

## Quick Install

### macOS App

> Switch styles in one click and customize iris, brows, size, and opacity live — no config edits required.

<p align="center">
  <a href="https://www.threerockstudios.com/nofear">
    <img src="previews/app-icon.png" alt="NoFear for macOS" width="88">
  </a>
  <br>
  <a href="https://www.threerockstudios.com/nofear">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="previews/download-macos-white.svg">
      <source media="(prefers-color-scheme: light)" srcset="previews/download-macos-black.svg">
      <img src="previews/download-macos-black.svg" alt="Download for macOS" height="44">
    </picture>
  </a>
</p>

### Manual

Copy the shaders to your Ghostty config folder:

```bash
git clone https://github.com/threerockstudios/ghostty-nofear-eyes.git
mkdir -p ~/.config/ghostty/shaders
cp ghostty-nofear-eyes/shaders/*.glsl ~/.config/ghostty/shaders/
```

Enable one in `~/.config/ghostty/config`:

```ini
custom-shader = shaders/cowsay-eyes-red.glsl
# custom-shader = shaders/cowsay-eyes.glsl
# custom-shader = shaders/cowsay-eyes-nofear.glsl
# custom-shader = shaders/nofear-twin.glsl
# custom-shader = shaders/nofear-perspective.glsl
# custom-shader = shaders/nofear-perspective-right.glsl
# custom-shader = shaders/nofear-cocked.glsl
# custom-shader = shaders/cowsay-eyes-ascii.glsl
custom-shader-animation = true
```

Reload Ghostty with `⌘⇧,` (macOS) or `Ctrl+Shift+,` (Linux).

For motion curves, compositing, and SPIR-V validation details, see [TECHNICAL.md](TECHNICAL.md).

## Inspiration

This pack started from the classic `cowsay -f eyes` ASCII art (`eyes.cow`), combined with 90s NO FEAR decal geometry and `watchful-eyes.glsl`.

<p align="center">
  <img src="previews/inspiration-cowsay.png" alt="cowsay -f eyes" width="389" height="200">
  <img src="previews/inspiration-nofear.jpg" alt="90s NO FEAR eyes" width="311" height="200">
</p>

## Credits

- **[@cmgriffing](https://x.com/cmgriffing)** for sharing the original [watchful-eyes](https://github.com/cmgriffing/ghostty-shaders/tree/main#watchful-eyes) shader live on stream when asked.
- [MIT License](LICENSE).
