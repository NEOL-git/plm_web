# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page, static marketing/landing site for the "New 솔루션팀 PLM 대시보드" (a Korean enterprise PLM analytics dashboard). It is plain HTML/CSS/JS with no framework, no build step, no package manager, and no tests. The entire page is `index.html`; everything else lives in `assets/`.

## Running

There is nothing to build. Serve the folder over HTTP (the hero `<video>`, fonts, and image load via relative URLs and need a real origin):

```powershell
python -m http.server 8000   # then open http://localhost:8000
```

Opening `index.html` via `file://` mostly works but can break video autoplay and font loading in some browsers — prefer the local server.

## Architecture & conventions

- **Single file, inline styles.** All markup and the page's structural CSS live in `index.html`. Section layout is written with **inline `style="..."` attributes** (carried over from the original design tool export). When editing a section, match that inline-style idiom rather than introducing classes/external CSS. Only cross-cutting behavior lives in the `<style>` block in `<head>`: scroll-reveal (`[data-reveal]`), the hero grid effect (`.hero-grid` / `.tile`), and the icon helper (`.ic`).

- **Assets are hash-named and were unpacked from a self-contained "bundler" export.** Files like `assets/a2a11a0f.bin` (fonts) and `assets/cf524b85.png` keep their original content-hash names — these are not arbitrary; don't rename them without updating every reference. Font files carry a `.bin` extension but are real `woff`/`woff2` (the `format()` hint in CSS is what matters, not the extension).

- **`assets/fonts.css` paths are relative to itself.** It lives in `assets/`, so its `url(...)` references are bare filenames (e.g. `url("a2a11a0f.bin")`), NOT `assets/...`. A common mistake is prefixing `assets/`, which resolves to `assets/assets/...` and silently breaks the fonts. Keep all paths relative; the site assumes no absolute/CDN URLs.

- **Icons are a local inline SVG sprite — no runtime/CDN dependency.** Near the top of `<body>` is a hidden `<svg>` defining `<symbol id="ic-...">` entries. Icons are used as `<svg class="ic" style="font-size:..;color:.."><use href="#ic-name"></use></svg>`; `.ic` sets `width/height:1em` and `fill:currentColor`, so font-size and color on the element drive icon size and color. To add an icon, add a new `<symbol>` to the sprite and reference it — do not reintroduce the Iconify web component or its network fetch.

## Hero "grid mask reveal" effect (the main piece of custom JS)

The hero plays a background `<video data-hero-video>` revealed through an overlay grid built at runtime by the inline `<script>` at the end of `index.html`:

- `buildGrid()` measures the hero and fills `.hero-grid` (a CSS grid) with `~76px` `.tile` divs. Each tile gets a `transition-delay` of `(row+col)*70ms` for a sequential top-left→bottom-right diagonal flip; adding `.revealed` flips tiles (`rotateX(92deg)` + fade) to expose the video.
- Tiles are intentionally semi-opaque glass (`background` gradient + inset highlight) so the grid reads clearly before flipping. Tune visibility via the `.tile` `background` alpha and timing via the `*70` stagger / `.tile` transition duration.
- On the video's `ended` event, both the video and grid fade out and are `display:none`d (the hero becomes its static dark gradient). The grid rebuilds on resize only while still visible.
- `prefers-reduced-motion` is honored throughout (tiles and `[data-reveal]` appear with no animation).

When changing the effect, keep the hero z-index order intact: video (`z0`) → gradient/glow overlays (`z1`) → `.hero-grid` (`z2`) → text content (`z3`).
