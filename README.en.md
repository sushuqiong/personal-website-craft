<div align="center">

**Skill Atelier · The Open Collection**

[Bilingual Launch](https://sushuqiong.github.io/agent-skills-showcase/launch-2026-12.html) · [Explore 13 public Agent Skills](https://sushuqiong.github.io/agent-skills-showcase/)

</div>

---

<div align="center">

# 🌌 Deep-Space Lab · Personal Website Skill

**From v1 to v87 — a complete build & iteration log of a zero-framework personal website**

Design principles, animation system, verification methodology, and **13 real pitfalls** (the most valuable part)

[![Website](https://img.shields.io/badge/live-sushuqiong.github.io-16a34a?style=for-the-badge)](https://sushuqiong.github.io/)
[![Stack](https://img.shields.io/badge/stack-vanilla%20HTML%2FCSS%2FJS-0ea5e9?style=for-the-badge)](#stack)
[![Iterations](https://img.shields.io/badge/iterations-v1%20%E2%86%92%20v87-f59e0b?style=for-the-badge)](#pitfalls)
[![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)

[中文](README.md) · [**English**](README.en.md)

<img src="docs/screenshots/01-hero.webp" width="860" alt="Hero">

</div>

---

## What this is

A reproducible reference for building a personal website that looks **designed**, not just functional —
the full iteration log of [sushuqiong.github.io](https://sushuqiong.github.io/) from v1 to v87.

It answers three questions:

| | Question | Where |
|---|---|---|
| 🎨 | How do you make a personal site **feel designed**? | [Design principles](#design-principles) |
| 🔧 | How do you add animations / a music player / theme switching to a static site **without breaking it**? | [Mechanics](#mechanics) |
| 🐛 | Why does "nothing changed" / "page is blank" / "elements overlap" / "text is invisible" happen? | [**13 pitfalls**](#-13-real-pitfalls) ⭐ |

---

## Preview

| Hero (starfield + light beams + mascot) | Content area (bright & rich) |
|---|---|
| ![hero](docs/screenshots/01-hero.webp) | ![content](docs/screenshots/02-content.webp) |

| Skills Hub | Skill showcase | WeChat picks |
|---|---|---|
| ![skills](docs/screenshots/03-skills.webp) | ![skillpage](docs/screenshots/04-skillpage.webp) | ![wechat](docs/screenshots/05-wechat.webp) |

---

## Stack

- **Zero framework, zero build**: vanilla HTML/CSS/JS, hosted directly on GitHub Pages. No npm, no bundler, no runtime CDN.
- **Scale**: 15+ pages · `styles.css` ~246 KB · `site.js` ~111 KB · all images WebP
- **One-file re-skin**: editing `styles.css` + `site.js` restyles the whole site including subpages
- **Only one external library**: Anime.js, vendored locally and **fully optional** (site works without it)

---

## Mechanics

### ⭐ Cache-busting version query (the single most important rule)

Every CSS/JS reference carries a version: `href="/assets/styles.css?v62"`.

**Bump it on every deploy** (`?v62 → ?v63`), or users (and the GitHub Pages CDN edge) keep serving the old file —
the user's verdict will be *"you didn't change anything"*.

### Three layers of safety for any "initially invisible" animation

1. Hide the initial state behind a **JS-added class** (`body.reveal-ready .reveal { opacity: 0 }`) so a JS failure leaves text visible
2. Force visibility under `@media print` and `@media (prefers-reduced-motion: reduce)`
3. A **2-second timeout fallback** in the IntersectionObserver setup that force-reveals everything

> Miss any layer and you get a blank page. Both happened on the real site.

---

## Design principles

1. **Content areas must be bright and rich** — never darken the whole site
2. **Scenery photos as subtle backgrounds** (behind translucent overlays), never as banner blocks
3. **Gradient transitions between sections**, never hard color seams
4. **Layered colour**: gold + red + blue + violet accents — avoid all-gold / all-black
5. **Modern sans-serif stacks**; for Chinese sites avoid Google Fonts (blocked in mainland China)
6. **Restrained but rich motion** — always have one memorable signature element
7. **Skeuomorphic texture beats piling on animations**

---

## ✨ Animation system

All guarded by `prefers-reduced-motion`, all pure CSS/JS:

Starfield canvas (mouse-repelling particles) · hero light beams & glow blobs ·
scroll-triggered title "blur dissolve" · section mini-map navigation · staggered cards ·
3D tilt cards · spotlight cards · magnetic buttons · skeuomorphic instruments ·
rooster mascot (SVG, click interactions, breathing halo) · vinyl music player · light/dark theme switching with FOUC guard.

---

## 🐛 13 real pitfalls

Every row corresponds to something a real user complained about.

| # | Symptom | Root cause | Fix |
|---|---|---|---|
| 1 | **Half the site's animations silently stopped** | A `const` used **before its declaration line** → `ReferenceError` (TDZ) → **all top-level initialisation after it aborted** | Move the use after the declaration; find it with `--enable-logging=stderr` |
| 2 | **Card content became unreadable** | A dark glass card was switched to white, while the digits used `background-clip: text` gradients | Keep dark-theme cards dark; re-check text contrast whenever you change colours |
| 3 | **Floating buttons overlapped the mascot** | Mascot grew 76→114px, siblings weren't adjusted | Drive positions from one CSS variable (`--rooster-top`) |
| 4 | **Animations never activated** | `initReveal()` ran before any `.reveal` element existed → early `return` → `reveal-ready` never added | Mark blocks first, or re-run init after marking |
| 5 | **Only the homepage improved** | Selectors matched `.hero` / `.section-head`, but subpages use `.article-header` | Grep class names across pages before generalising |
| 6 | **A responsive branch "didn't work"** | Headless Edge defaults to an 800×600 viewport | Always pass `--window-size=1440,900` when screenshotting |
| 7 | **Titles became invisible** | `color: transparent` + `background-clip: text` fails in some renderers | Keep critical text solid + glow; gradient only for decoration, with an `@supports not` fallback |
| 8 | **Large blank areas** | `.reveal { opacity: 0 }` never triggered | The three safety layers above |
| 9 | **3D tilt stopped working** | Entrance animation used `transform: translateY`, clobbering tilt's `perspective()` | Use the standalone `translate` property |
| 10 | **Manifesto text permanently empty** | JS cleared the DOM and re-typed it; a stalled chain never restored it | Keep text static in HTML; enhance with JS only |
| 11 | **Subpage backgrounds vanished** | A later `background: transparent` overrode per-page backgrounds (same specificity, last wins) | Re-declare the final intent at the end of the file |
| 12 | **"You didn't change anything"** | Version query not bumped | Bump `?vN` every deploy and verify live |
| 13 | **Images deleted by accident** | Bulk-deleted "unused" images without grepping references | Grep all references first; restore with `git checkout --` |

---

## Verification methodology

Don't trust "it should work". Every change goes through:

```
① node --check assets/site.js            # syntax
② brace balance check (CSS)              # structure
③ Edge headless --dump-dom               # rendered DOM — did the JS actually run?
④ --enable-logging=stderr + grep errors  # uncaught exceptions (critical!)
⑤ PIL pixel inspection                   # do expected visual features exist?
⑥ OCR cross-check                        # is text really visible?
⑦ curl live with ?cb=RANDOM              # are the new rules actually served?
```

**Rule of thumb**: whenever *"some code mysteriously doesn't run"*, start with step ④ —
one uncaught `ReferenceError` silences everything after it.

---

## Reproduce

```bash
git clone https://github.com/sushuqiong/personal-website-craft.git
# Read SKILL.md — the full tutorial with code snippets

# The site itself:
git clone https://github.com/sushuqiong/sushuqiong.github.io.git
cd sushuqiong.github.io
python -m http.server 8777
```

After any CSS/JS edit: bump `?vN` → `node --check` → push → wait 90s → verify live.

---

## License

[MIT](LICENSE) — free to learn from, copy and adapt. A ⭐ **star** is much appreciated 🙌

<div align="center">

**Write down the pitfalls you hit, so the next person doesn't have to.**

</div>
