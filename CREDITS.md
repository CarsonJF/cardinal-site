# Credits — Cardinal Systems

**Standing on the shoulders of giants.**

Cardinal Systems is a personal AI ecosystem built in the open, on top of extraordinary
open-source software, runtimes, typefaces, and visual design studies. Every project below
shaped something you can see or touch in Yui, Pixie Harness, Fluctlight, or the Cardinal Core.

- Website: [carsonjf.io/cardinal](https://carsonjf.io/cardinal)
- Full credits page: [credits.html](credits.html)
- Built by [CarsonJF](https://x.com/SirCarsonJF)

---

## 01 — Software & Runtimes

| Project | Role in Cardinal Systems | License |
| --- | --- | --- |
| **Rust** | Systems language underneath Pixie Harness, Cardinal Core, and every native surface | MIT / Apache-2.0 |
| **wgpu** | Cross-platform GPU rendering and compute for the native Yui avatar | MIT / Apache-2.0 |
| **winit** | Windowing and input across Windows, macOS, and Linux | Apache-2.0 / MIT |
| **Tokio** | Async runtime for voice capture, tool calls, and model routing | MIT |
| **Blender 5.2 + Cycles** | 3D device turntables and product stills, modeled, lit, and rendered in Cycles | GPL-2.0-or-later |
| **Three.js / WebGL 2** | Shader and instancing patterns behind Fluctlight's zoomable neural sphere | MIT |
| **vello** | GPU vector rendering research informing the native UI and text pipelines | Apache-2.0 / MIT |
| **parley** | Text layout and shaping for crisp native typography | Apache-2.0 / MIT |
| **fontique** | Font discovery and fallback for Michroma, Inter, and JetBrains Mono | Apache-2.0 / MIT |
| **cpal** | Low-latency audio input and output for push-to-talk and spoken replies | Apache-2.0 |
| **rodio** | Audio playback and mixing for Yui's voice and interface sound design | MIT |
| **whisper-rs** | Local speech-to-text bindings that turn a held key into a request | MIT |
| **SQLite** | Durable local store for memory indexes, traces, and permission policy | Public Domain |
| **Home Assistant** | Smart-home bridge for lights, scenes, climate, and sensors | Apache-2.0 |
| **Executor** | Unified tool mesh for email, calendar, docs, and repositories | Open Source |
| **FFmpeg** | Encoding and muxing for the product film and 60fps device loops | LGPL-2.1+ / GPL-2.0+ |

### Typefaces

| Typeface | Role | License |
| --- | --- | --- |
| **Michroma** | Wide display face for the wordmark and section headlines | SIL OFL |
| **Inter** | Neutral UI and long-form body face | SIL OFL |
| **JetBrains Mono** | Telemetry, tool traces, labels, and millisecond counts | SIL OFL |

---

## 02 — Design & Visual Ideation

| Study | Creator | Contribution |
| --- | --- | --- |
| **Altitude Gradient Palette** | @yasirahmadnoori | Atmospheric blue-to-magenta range anchoring the site's depth |
| **Dither Waves & Pixel UI** | @_crisjav / UX Pilot Labs | Ordered-dither cloud studies and pixel interface language |
| **Dots Engine** | @dobroslav_dev | Particle and dot-field techniques behind Fluctlight nodes and motes |
| **Pixel Agent Status** | @HeyAnantJ / PixilUI | Compact animated status language for agents and voice states |
| **LED Dot-Matrix Loader** | @uixamjad | 7×7 LED matrix patterns for system and agent status pills |
| **Free Dither & Textures** | @MarceloDesignX | Dither and grain references for tactile obsidian surfaces |
| **Dither & Texture Studies** | @zahragr8r | Additional texture and depth studies for the page atmosphere |
| **ASCII & Halftone Studies** | @Skirook | Character-grid and halftone experiments behind telemetry treatments |
| **awesome-design-md** | VoltAgent | Curated design reference for documentation and interface decisions |
| **unslop** | Damir Sokolovsky | Practical guide to removing generic AI aesthetics |

---

## 03 — Media & Render Pipeline

- Device turntables: modeled and lit in **Blender 5.2**, rendered with **Cycles** at 60fps,
  then encoded to H.264 MP4 and VP9 WebM for the web.
- Product film: a 32-second, four-chapter reel compiled from the Cycles device footage and
  typographic chapter cards, encoded with **FFmpeg** (H.264 + AAC).
- Fluctlight sphere: hand-written **WebGL 2** instanced line and dot shaders with a two-pass
  bloom chain, no third-party runtime.
- Page atmosphere: integer-2px **Bayer 4×4 ordered dithering** painted at runtime on a 2D canvas.

---

## 04 — A Note on Attribution

**Licenses remain with their authors.** Cardinal Systems is an independent personal project and
is not affiliated with or endorsed by any of the projects or designers listed here. Names and
marks belong to their respective owners, and each dependency remains under its own license.

If you believe an attribution is missing or incorrect, please reach out on X so it can be
corrected: [@SirCarsonJF](https://x.com/SirCarsonJF).

---

← [Back to Cardinal Systems](./)
