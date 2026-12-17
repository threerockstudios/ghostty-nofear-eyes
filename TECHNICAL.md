# Technical Architecture

All eight shaders in [`shaders/`](shaders/) are self-contained, zero-dependency GLSL fragment shaders targeting Ghostty's Shadertoy-style custom shader interface (Metal on macOS via SPIR-V cross-compilation, OpenGL on Linux).

---

## Ghostty Uniforms & Coordinate Space

Each shader consumes Ghostty's standard post-process uniforms:

| Uniform | Purpose |
| :--- | :--- |
| `iChannel0` | Rendered terminal framebuffer texture |
| `iResolution` | Pane pixel dimensions (`xy`) |
| `iTime` | Elapsed shader time in seconds |
| `iCurrentCursor` / `iPreviousCursor` | Caret bounding rects (`xy` = `-X, +Y` corner, `zw` = width, height in pane pixels) |
| `iTimeCursorChange` | Timestamp of the most recent cursor move |
| `iBackgroundColor` / `iForegroundColor` | Active Ghostty theme sRGB colors |

Local geometry is evaluated in centered Y-up coordinates scaled by `scale = min(0.125 * iResolution.x, 0.34 * iResolution.y)` with analytical pixel-width antialiasing `aa = 1.15 / scale`, keeping line weights crisp across Retina displays and arbitrary split dimensions.

---

## Oculomotor Motion Model

### Main-Sequence Saccades (`saccade`)

Cursor movement from `iPreviousCursor` to `iCurrentCursor` drives a distance-scaled ballistic curve modeled after the oculomotor main sequence:

- Duration scales with normalized jump length `jumpNorm` from `95 ms` (small typing steps) up to `215 ms` (cross-pane jumps).
- Time is warped with `pow(u, 0.82)` through a C2 quintic smootherstep (`6u^5 - 15u^4 + 10u^3`) for a brisk launch and soft landing with zero initial velocity pop.
- Jumps above `jumpNorm > 0.14` add a damped physiological settle overshoot (up to ~`2.2%`) after `58%` of the saccade duration.

### Delayed Brow & Socket Follow-Through (`headFollow`)

Brows and eye sockets track the same target through a slower, overdamped quintic curve (`250–520 ms`, `pow(u, 0.88)`). Eyes dart to the caret first while `faceShift` (~2–3% translation + slow `sin(1.38 * iTime)` breathing) and `pBrow` (`1.38x` parallax) settle a beat later. Large cursor jumps also trigger a brief damped `startle` widen.

### Strictly Parallel Binocular Gaze

Rather than computing independent left/right eye-to-cursor vectors (which causes cross-eyed convergence when the cursor passes near the center), a single target vector `dBinoc` is measured from the nose bridge (`bridgePx`) and compressed smoothly via:

```glsl
vec2 binocGaze = dBinoc * inversesqrt(1.0 + dot(dBinoc, dBinoc) * 0.85);
```

Both eyeballs share this unified vector so binocular alignment stays strictly parallel everywhere on screen.

### Fixational Micro-Drift & Idle Glances

- **`microDrift(iTime)`**: Sum of three incommensurate sine/cosine frequencies on X and Y (attenuated to 45% during active typing, 100% at rest) so stationary eyes remain subtly alive.
- **`computeIdleGaze`**: After `idleStart = 3.1 s` without cursor movement, gaze smoothly blends (`quintic` over `620 ms` for eyes, lagged by `120 ms` / `820 ms` for brows) into hashed idle poses with jittered `1.0–4.3 s` dwell times, alternating between direct viewer eye contact (`directLook = 1.0`), room scans, and sharper side-glances.

---

## Geometry, Shading & Corneal Parallax

- **Procedural SDFs**: Eye sockets, variable-width 90s brush-ink contours, flared brow hooks, and under-eye creases are built analytically from exact quadratic Bézier distance queries (`udBezierT`) combined with polynomial smooth min/max (`smin` / `smax`). For `cowsay-eyes-ascii.glsl`, the canonical `48×9` `eyes.cow` character matrix is packed into `72` 32-bit integers (`6 × 5-bit` glyphs per `uint`) and rasterized with 26 analytical vector SDF monospace glyphs for infinite Retina sharpness, sculpted symmetric sclera openings, selectable minimalist ASCII pupils, and subtle dark-mode CRT phosphor glow.
- **3D Spherical Sclera & Gaze Foreshortening**: Inside each socket, a dome normal (`nSclera`) shaded from an upper-left key light combines with rim ambient occlusion (`rimAO`) and an upper-lid cast shadow band. Gaze is mapped onto a curved eyeball via `gSph = gaze * inversesqrt(1.0 + 0.35 * dot(gaze, gaze)) * 1.16`, and iris coordinates are foreshortened along the gaze axis (`squash = 1.0 / (1.0 - 0.15 * gMag * gMag)`) so irises turn elliptically in 3D near socket rims.
- **Iris, Pupil & Corneal Parallax**: Layered radial iris streaks, darkened limbal ring, jet-black pupil (dilating subtly on direct eye contact), and dual specular catchlights shifted by corneal depth parallax (`relCornea = rel + gSph * 0.032`).

---

## Eyelid Coupling & Variable Blinking

- **Bidirectional Eyelid-Gaze Coupling**: Upper eyelids track downward gaze (`lidDown`), lower eyelids gently squint on upward gaze or direct contact (`lidSquint`), and sockets open slightly on upward gaze or sudden jumps (`lidOpenBoost`).
- **Organic Variable-Interval Blinking (`computeBlink`, `singleBlink`)**:
  - Evaluates current and previous `4.35 s` hashed cycles (yielding ~`1.8–6.4 s` intervals without boundary clipping).
  - Each blink uses an asymmetric `265 ms` envelope (fast ease-in close over 30%, soft hold, cushioned open over 57%), with hashed duration variations (`0.92–1.32x`) for occasional slower brooding blinks and a 26% chance of a brisk double-blink.
  - Right eye trails the left by `11 ms` (`eyeLag = 0.011`) for subtle biological asymmetry.
  - Large cursor jumps (`jumpNorm > 0.62`) occasionally trigger a partial saccade-blink synergy.
  - Closed lids meet along a curved tilted seam (`meetY`) with inked upper and lower lash lines.

---

## Background Compositing & Theme Adaptation

### Text & Caret Preservation (`blendBackground`)

1. Pixels inside `iCurrentCursor` return the untouched `terminal.rgb` immediately so the active caret is never tinted.
2. Unpremultiplied `terminal.rgb / max(terminal.a, 0.001)` is compared against both native sRGB `iBackgroundColor` and `toLinear(iBackgroundColor)` using a fixed-point guard (`linearError + 0.002 < nativeError`) to auto-detect whether Ghostty's framebuffer is linear or sRGB without false-positive double-gamma darkening on pure `#ffffff` / `#000000` native sRGB themes.
3. Pixels deviating from the background color are masked out (`1.0 - smoothstep(0.001, 0.025, error)`).
4. `nearbyInk` samples a soft margin around antialiased subpixel text edges: four cardinal taps at `±1.6 px` (attenuating by up to `84%`) on dark themes, smoothly expanding to an 8-neighbor ring (cardinal + `0.707r` diagonal taps at `r = 1.9 px`, attenuating by up to `90%`) on light themes to keep dark glyphs crisp without jagged cutouts.

### Dark & Light Theme Blending

Theme brightness is sampled continuously from Rec. 709 background luminance:

```glsl
float lightTheme = smoothstep(0.32, 0.76, dot(iBackgroundColor, vec3(0.21, 0.72, 0.07)));
```

Dark themes preserve full atmospheric contrast, while light themes smoothly interpolate into a theme-harmonized palette derived from `iBackgroundColor` and `iForegroundColor`: structural ink, sculpted brows (with upper bevel sheen), and creases soften into readable graphite/charcoal so dark terminal text remains legible right over the artwork; sclera, eyelids, and drop shadows inherit the active paper/pastel tint; and chromatic irises retain lively ruby/teal vibrancy with crisp specular catchlights.

---

## Validation & Tuning

### Ghostty Config Validation

```bash
ghostty +validate-config
```

*(On macOS when `ghostty` is not on `PATH`, run `/Applications/Ghostty.app/Contents/MacOS/ghostty +validate-config`.)*

### SPIR-V Shader Validation (`glslangValidator`)

Ghostty compiles custom shaders through GLSL `#version 450` / SPIR-V. To verify zero syntax or type errors offline, prepend Ghostty's uniform preamble (`iResolution`, `iTime`, `iChannel0`, `iCurrentCursor`, `iPreviousCursor`, `iTimeCursorChange`, `iBackgroundColor`, `iForegroundColor`) and compile with:

```bash
glslangValidator -V -S frag /tmp/wrapped-shader.frag -o /tmp/wrapped-shader.spv
```

### Quick Tuning Constants

Inside `mainImage` / `computeBlink` of any shader file:

- **`scale`** (`min(0.125 * iResolution.x, 0.34 * iResolution.y)`) — overall eye size relative to the terminal pane.
- **`idleStart`** (`3.1`) — seconds after the last cursor move before idle glances begin.
- **`period`** (`4.35` in `computeBlink`) — base blink cycle interval in seconds.
