# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A premium single-file digital wedding invitation for Bobbili Veeramani (bride) & Pamu Gopi Chand (groom), wedding on 18 December 2026.

- **`index.html`** — the production site (Netlify entry point). This is the file to edit. It is a full redesign: Royal Indian Heritage × Contemporary Luxury.
- **`Veeramani & Gopi Chand — Wedding Invitation.html`** — the original uploaded invitation, kept untouched as the content source of truth.
- **`backup/…ORIGINAL.html`** — a backup copy of that original.
- **`assets/`** — static media (e.g. `music.mp3`, see `assets/README.txt`) and **`assets/js/`** holding **vendored GSAP + ScrollTrigger** (`gsap.min.js`, `ScrollTrigger.min.js`, v3.12.5).
- **`review-screenshots/`** — rendered QA captures (not deployed).

No build, lint, or test step. Open `index.html` directly in a browser, or deploy the folder to Netlify as-is (static, `index.html` served at root). External resources: Google Fonts (`<link>`) and the two **locally-vendored** GSAP files (deliberately not a CDN, so the site is fully self-contained offline/on Netlify). All CSS is in one `<style>` in `<head>`; all app JS in one `<script>` before `</body>` (after the two GSAP `<script src>` tags).

## Centralized configuration (single source of truth)

All wedding data lives in the **`CONFIG` object** at the top of the `<script>` in `index.html`. Edit the wedding details there — nowhere else:

- `CONFIG.muhurtham.iso` (`2026-12-18T04:39:00+05:30`) is the **one** canonical timestamp. The countdown, Google Calendar link, and WhatsApp text are all derived from it — there is no duplicated machine-date anymore.
- Display text (couple names, date labels, venues, hashtag) is injected into the DOM via `data-field="path.in.config"` attributes; links via `data-href="…"`. Elements keep a hardcoded fallback as a no-JS safety net, but `CONFIG` always wins at runtime.
- Maps URLs live in `CONFIG.events.*.maps` and are preserved exactly from the original.

## Page flow

1. **Envelope gate** (`#gate`, fixed, z-100, `role="button"`) covers the page; body is `locked` (no scroll). Tap / Enter / Space triggers `openGate()` → the opening timeline → `afterOpen()` which unlocks scroll, shows the music button, and starts the hero + scroll choreography. See **Motion architecture**.
2. **Snap scrolling (no forced auto-scroll).** `html` has `scroll-snap-type: y proximity`; each top-level section (`main > section, footer.closing`) is `scroll-snap-align:start` with `min-height:100svh`, so sections snap into view as the guest scrolls — guest-controlled, nothing moves on its own. Disabled under `prefers-reduced-motion`. A `safetyIO` IntersectionObserver reveals any `[data-anim]` element that a fast snap-swipe left hidden.
3. **Countdown** (`#countWrap`) ticks every second from `CONFIG.muhurtham.iso`; the `+05:30` offset makes it correct in every timezone. At/after the moment it swaps to a graceful completed message.
4. **Share**: WhatsApp, Add-to-Calendar, and Copy-Link are built at runtime from `CONFIG` + `location.href`.

## Motion architecture (the heart of V2)

A head script sets `<html class="motion">` or `class="reduce"` before paint. The app script computes `MOTION = motion-class && GSAP-loaded`; if GSAP is missing it falls back to `reduce`. Two independent concerns:

- **Functional core** (always runs, GSAP-independent): config binding, countdown, share/calendar, copy, music, and `openGate()`. The site is fully usable even if GSAP never loads.
- **Motion module** (only when `MOTION`): registers ScrollTrigger and drives four art-directed timelines + scroll scenes. Because the script is `"use strict"`, functions declared inside the `if(MOTION){}` block are **block-scoped** — the opening/hero/scene setup are therefore exposed on `window.__open`, `window.__hero`, `window.__setup` so the outer `afterOpen()` can call them. (Don't "tidy" these into bare inner `function` declarations — that reintroduces the `heroIntro is not defined` bug.)

Timelines: **(1) ambient intro** on load — warm light → gold corner ornaments self-draw (stroke-dash) → garland descends → envelope + V&G seal illuminate → hint. **(2) `__open`** — seal dissolves → flap `rotateX` (3D, `perspective` on `.envelope`) → letter emerges → expands → gate `autoAlpha` out. **(3) `__hero`** — scene mask-reveal (`clip-path inset`) → garlands/strands descend → Om → bride name (mask slide) → ampersand → groom name → vows → keyline → scrollcue → petals start. **(4) `__setup`** (ScrollTrigger) — section `.title`s reveal as staggered word-masks (manual split; GSAP SplitText is paid and avoided), `[data-anim]` fades, `.flourish` scaleX, `[data-anim-group]`→`[data-anim-item]` stagger, `.trad` reveals, `.timeline-line` scrub-draw, and **desktop-only parallax** on `[data-depth]` via `gsap.matchMedia`.

Atmosphere/depth: fixed `.atmosphere` (light, rays, vignette, pattern, corner mandalas), a `#petals` **canvas** particle system (marigold petals + gold flecks; ~9 mobile / ~20 desktop; pauses on `visibilitychange`; never runs under reduce), and the hero `.hero-scene` (`scene-palace` SVG silhouette, `hs-garland-top`, `hs-strand` side garlands, `hs-light`).

**Reduced-motion / fallback**: no GSAP work at all — content is visible by default (nothing is hidden except under `.motion`), the gate opens with a simple CSS fade, and no petals/parallax.

### Motion gotchas (learned the hard way — keep these true)

- **GSAP `yPercent`/`y` clobbers a CSS `transform`.** Any element GSAP moves must NOT rely on `transform:translateX(-50%)` for centering — center it with `left:0;right:0;margin-inline:auto` instead (see `.hs-garland-top`, `.env-seal`). Parallaxed `[data-depth]` elements likewise must have no base transform.
- **SVG `<use>` clones into shadow DOM** that document CSS/JS can't select or measure. The draw-on corner ornaments use **inline `<path class="draw">`** (not `<use>`) so `getTotalLength()` + dash animation work.
- **Don't wrap script-font text in an `overflow:hidden` reveal mask.** The couple names (Great Vibes) have flourishes that paint outside their text box; a mask-slide reveal (`overflow:hidden`) clipped the trailing `d` of "Gopi Chand". The names now reveal with a plain **opacity + y fade** (`.couple-names .mask` is `overflow:visible`). A box-based clip check won't catch this — the *ink* overflows while the *box* doesn't; inspect the render.
- **Never size an inline `<svg>` by `position:absolute; inset:0` alone.** Chrome stretches it to the box; **Safari/iOS uses the SVG's intrinsic size instead**, so it renders oversized (this caused the couple-section arch frame to dangle its legs through the names on iPhone while Chrome looked fine). Always give decorative SVGs an explicit `width` (height may be `auto`). The couple medallions were rebuilt as plain cards with a box-shadow gold ring — no framing SVG at all. **Headless Chrome will NOT catch Safari-only bugs** like this one or missing `-webkit-backdrop-filter`; reason about WebKit explicitly.
- **ScrollTrigger start must be reachable.** After web-fonts reflow the page, cached trigger positions shift; a bottom element's `start:'top 88%'` could exceed max-scroll and never fire (the `.foot` bug). Simple reveals use `start:'top bottom-=40'` (always reachable) and `__setup` calls `ScrollTrigger.refresh()` on `fonts.ready` and once more after a delay.
- **CSS Grid sparse auto-placement drops items to a new row.** In the traditions timeline, a `.trad.left` has the text in source order *before* the medallion but assigned a *later* column; without an explicit `grid-row`, sparse packing couldn't backtrack and pushed the medallion to row 2 (medallion appeared *below* its heading). Every `.trad` cell is pinned to `grid-row:1`. Keep it. The Varamala medallion uses a single `#marigold` flower (a full garland swag looked cramped in the round medal).

## Marigold garland

The `orn-garland` (and its gate/hero/closing instances) is built from a reusable `#marigold` **flower** symbol (12 outer + 8 inner petals via `<use>` of `#mpa`/`#mpb`, radial-gradient center) strung on a fine green line with `#mleaf` leaves — a deliberate upgrade from the earlier flat concentric-circle "beads with triangles," which read as crude. Note the nested `<use>` (document → `orn-garland` → `marigold` → petal); Chrome renders this fine. Keep petals (the `#petals` canvas) subtle (low per-particle alpha, small radius) so they read as drifting petals, not smudges on the light hero.

## Music (portable — no Claude dependency)

The original hid an editor panel that embedded audio and **republished the artifact via `window.claude.use('artifact')`** — Claude-only, non-functional on Netlify. That mechanism (`SRC0`, `pub()`, `ART`, `#mp` panel) has been **removed**.

The replacement (`Music` module + `#music` toggle button):

- **Guest playback**: a floating toggle, shown after the gate opens. Plays `CONFIG.music.src` (a static file) if set, else a soft Web-Audio melody fallback.
- **User-initiated only — there is NO autoplay.** Playback starts only on a tap of the toggle (or restores a prior `localStorage` "on" choice, which only resumes inside the gate-open user gesture). This satisfies browser autoplay policy and the "audio must be user-controlled" requirement.
- **Configuration / asset storage**: the song is a static file set via `CONFIG.music.src` (currently `assets/slowed--reverb--flute-version.mp3`, ~62s, loops) — no backend, no external storage, no in-browser publish. To change it, drop a new file in `assets/` and update `CONFIG.music.src` (or replace the file, keeping the name), then redeploy.

## Decorative system

Ornaments are **inline SVG** (not raster/CSS-gradient filler), defined once as `<symbol>`s in a hidden sprite and referenced via `<use href="#id">`: `orn-mandala`, `orn-arch` (ogee arch), `orn-flourish` (divider), **`orn-vine`** (delicate gold wild-rose line-art — used for the gate/hero/closing garlands, recolored per section via `currentColor`), `scene-palace` (mandap/palace silhouette), plus `ic-*` UI icons. The chunky `orn-garland`/`marigold`/`orn-strand`/`orn-kalash`/`orn-lotus`/`orn-sweets`/`orn-haldi` symbols are now unused (kept, not referenced). `assets/img/` may hold user reference images (e.g. licensed clipart) — those are gitignored; decorative art is built as original SVG instead. The V&G wax seal and the draw-on gate corners are inlined directly (not `<use>`) — see Motion gotchas. This keeps the site standalone, crisp at any size, lightweight, and licensing-clean (a deliberate choice over raster/AI backdrops). Two gradients (`gGold`, `gSeal`) are shared defs.

## Design system

CSS custom properties in `:root`: `--burgundy #571B2B`, `--wine #35101D`, `--gold #C49A45`, `--champagne #E8D5A7`, `--ivory #FAF6ED`, `--marigold #C77B36`, `--ink #35251F`. Fonts: Playfair Display (`--display`, headings), Cormorant Garamond (`--serif`, body), Great Vibes (`--script`, restrained accents — couple names, hashtag, monograms). Sections alternate ivory `.section` and deep `.band` (burgundy→wine) for cinematic rhythm. Layout is mobile-first; fluid `clamp()` sizing; verified no horizontal overflow at 390/1280.

## Design direction

- **Royal Indian Heritage meets Contemporary Luxury.**
- **Burgundy, antique gold, and warm ivory** palette.
- **Premium editorial typography** with strong hierarchy.
- **Elegant Indian ornamental elements** (mandala, ogee arch, marigold garland, lotus, kalash, wax seal).
- **Cinematic but restrained** animation.

## Design quality standards

- No generic template aesthetics · no excessive gradients or glowing effects · mobile-first visual quality · intentional spacing and typography. (Sections: Hero → Couple cards → Wedding Events cards → Countdown → Share → Closing. The old Sacred Traditions section was removed at the client's request; its `.trad`/`.timeline` CSS and the `orn-kalash/lotus/sweets/haldi` symbols are now unused but kept.)

## Technical constraints

- **Preserve the standalone single-file HTML architecture.** No React/Next/Tailwind/bundler. An `assets/` folder for media is fine.
- **Preserve verified wedding information** exactly (names, date, 4:39 AM muhurtham, venues, map links, hashtag, bride/groom labels). Treat as ground truth; flag conflicts rather than changing them.
- **Keep everything in `CONFIG`** — one source for dates/URLs/content.
- **Keep Netlify static-hosting compatibility**: relative paths, no server code, no build step.
- **Avoid unnecessary dependencies** — vanilla HTML/CSS/JS + inline SVG. The one sanctioned library is **GSAP + ScrollTrigger**, vendored locally in `assets/js/` (not a CDN). Don't add more.

## Must-preserve functionality

Envelope opening · hero/section motion choreography · countdown · WhatsApp / Calendar / Copy-Link · both Maps directions · user-controlled music · reduced-motion support (`.reduce` path shows everything, simple gate fade, no petals/parallax).

## Not invented / reported gaps

The **Reception has no published date or time** in the source. It is intentionally left unspecified (venue + directions only) — do not fabricate one. No couple photographs exist; monogram initials (V / G) are used instead — do not generate fake photos.

## Quality assurance

- **Rendered inspection, not source-reading**: screenshots + assertions were run against real Chrome (headless) via `puppeteer-core` (installed in a temp dir; Playwright isn't available, the installed **Google Chrome** is driven directly). See `review-screenshots/`.
- The motion check (`check2.js` pattern) loads the page, waits out the intro, clicks `#gate`, waits the full ~8–9s opening+hero sequence, then **scrolls the whole page and asserts no `[data-anim]`/`.title .w` element is stuck at opacity 0** — this is how the `.foot` ScrollTrigger bug was caught. It runs three modes: desktop, mobile, and **emulated `prefers-reduced-motion`**.
- Verified (all three modes): no console/page errors, no horizontal overflow (checked 360/390/430/768/1024/1440), gate opens, hero timeline completes (`om`/names/`keyline` all reach opacity 1), nothing stuck, countdown accurate, and computed WhatsApp/Calendar/Maps URLs correct (calendar `20261217T230900Z/20261218T020900Z` = 4:39 AM IST + 3h).
- Checklist before done: gate + hero + scroll choreography play · no stuck-hidden content after scrolling · reduced-motion shows everything · all buttons/links work · countdown accurate · Maps/WhatsApp/Calendar correct · audio user-controlled · no JS errors · no layout overflow.
