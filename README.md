# Meridian — Museum of Contemporary Light

Live: https://anatolilavra-droid.github.io/Meridian/

Part of my [portfolio](https://anatolilavra-droid.github.io/Portfolio/).

![Meridian preview](docs/preview.png)

A single-page museum site built around a scroll-scrubbed WebGL corridor:
scroll down and the camera dollies through six rooms, each spotlighting a
different (procedurally generated) painting. Plain HTML5 / vanilla JS — a
single self-contained `index.html`, no build step, no bundler.

## Sections

1. **Hero** — full-bleed intro with a GSAP entrance timeline and a
   scroll-scrubbed parallax fade
2. **The Corridor** — the centerpiece: a `position: sticky` canvas pinned
   via GSAP ScrollTrigger while the camera moves down a Three.js corridor
   scene, six framed "paintings" (procedurally textured on a `<canvas>`)
   lighting up as the camera passes, with a live room counter and progress
   rail
3. **About** — founding copy with a drop-cap opener and collection stats
4. **Exhibitions** — three current-show cards
5. **Visit** — hours / address / admission / access, reserve-a-time CTA
6. **Footer**

## Graceful degradation

The corridor is genuinely optional — the page works fully without it:

- **`prefers-reduced-motion: reduce`** — skips the 3D corridor entirely and
  renders a static six-room grid (`.corridor-fallback`) instead
- **No WebGL support** — same static fallback, detected via a real
  `canvas.getContext('webgl')` probe
- **GSAP/ScrollTrigger/Three.js fail to load** (CDN blocked, offline,
  ad-blocker) — a hard dependency check reveals all hero content at full
  opacity and swaps in the static fallback, instead of leaving the page
  stuck behind the loader
- A `setTimeout` safety net force-hides the loader after 4.5s no matter
  what, so a slow or failed script load never traps a visitor behind it

## Tech stack

- Three.js r128 (`WebGLRenderer`, `PerspectiveCamera`, `SpotLight` +
  `PointLight`, canvas-generated painting textures)
- GSAP 3.12.5 + ScrollTrigger (pin + scrub-driven camera dolly, entrance
  timelines, header solid-on-scroll)
- Vanilla JS, no framework
- Fraunces / Newsreader / IBM Plex Mono via Google Fonts

Three.js and GSAP are loaded from cdnjs (pinned versions, matching the
`outputEncoding` / `sRGBEncoding` API those exact releases expose).

## Running locally

Static site, no build step:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE).
