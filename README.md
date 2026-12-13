<div align="center">

<img src="previews/hero.png" alt="cowsay-eyes-red" width="760">

# ghostty-nofear-eyes

Animated cursor-tracking eye shaders for [Ghostty](https://ghostty.org/), inspired by `cowsay` (`eyes.cow`) and 90s NO FEAR decals. They follow your cursor smoothly, blink on their own, and adapt to dark and light themes without getting in the way of text.

</div>

## Visual Gallery

**Demo:** [Ghostty + Vim (`nofear-twin.glsl`)](previews/demo.mp4)

### [`cowsay-eyes.glsl`](shaders/cowsay-eyes.glsl)
Classic `eyes.cow` silhouette with teal irises. ([static png](previews/cowsay-eyes.png))

![cowsay-eyes](previews/cowsay-eyes.gif)

### [`cowsay-eyes-red.glsl`](shaders/cowsay-eyes-red.glsl)
Classic `eyes.cow` silhouette with red irises. ([static png](previews/cowsay-eyes-red.png))

![cowsay-eyes-red](previews/cowsay-eyes-red.gif)

### [`cowsay-eyes-nofear.glsl`](shaders/cowsay-eyes-nofear.glsl)
Classic `eyes.cow` silhouette with red irises and obsidian-black NO FEAR brows. ([static png](previews/cowsay-eyes-nofear.png))

![cowsay-eyes-nofear](previews/cowsay-eyes-nofear.gif)

### [`nofear-twin.glsl`](shaders/nofear-twin.glsl)
Symmetric V-angled 90s NO FEAR brush-ink eyes. ([static png](previews/nofear-twin.png))

![nofear-twin](previews/nofear-twin.gif)

### [`nofear-perspective.glsl`](shaders/nofear-perspective.glsl)
3/4 perspective NO FEAR eyes with a sweeping horn-hook brow. ([static png](previews/nofear-perspective.png))

![nofear-perspective](previews/nofear-perspective.gif)

### [`nofear-cocked.glsl`](shaders/nofear-cocked.glsl)
Asymmetric cocked-eyebrow NO FEAR eyes. ([static png](previews/nofear-cocked.png))

![nofear-cocked](previews/nofear-cocked.gif)

## Quick Start

Copy the shaders to your Ghostty config folder:

```bash
git clone https://github.com/exwyezed/ghostty-nofear-eyes.git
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
# custom-shader = shaders/nofear-cocked.glsl
custom-shader-animation = true
```

Reload Ghostty with `⌘⇧,` (macOS) or `Ctrl+Shift+,` (Linux).

For motion curves, compositing, and SPIR-V validation details, see [TECHNICAL.md](TECHNICAL.md).

## Credits

- **cmgriffing** ([Twitter](https://twitter.com/cmgriffing) / [Twitch](https://www.twitch.tv/cmgriffing)) for sharing the original `watchful-eyes.glsl` shader live on stream when asked.
- `cowsay` (`eyes.cow`) and classic 90s NO FEAR decals.
- [MIT License](LICENSE).
