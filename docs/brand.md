# Brand and visual language

Hackbot's identity is restrained on purpose. It should feel like the dashboard it comes from: dark, calm, exact, and confident enough not to raise its voice. Colour is information, not decoration.

This page is for anyone writing a diagram, building a page or using Hackbot's assets. The assets themselves are in [`docs/assets/`](assets/).

## The mark

**BrandMark** is the same three-layer mark used in the Hackbot dashboard. It is the only logo; there is no alternate symbol.

- Three stacked, flat parallelograms - the top layer solid white, the second at 62% opacity, the third at 32%.
- Shown on the `#121212` page colour, or on any dark surface from the palette. On a full-bleed dark tile it stays white and grey; it is not tinted.
- It reads as layers of an application stack seen at an angle - the surface, the structure beneath it, and what lies further down. That is the product in one shape.

| File | What it is | Use it for |
| --- | --- | --- |
| [`brandmark.svg`](assets/brandmark.svg) | Mark alone, transparent background, `viewBox 0 0 32 32` | Footers, headers, diagrams - always on a dark surface |
| [`brandmark-tile.svg`](assets/brandmark-tile.svg) | Mark on a 1024 × 1024 `#121212` tile | App icon, avatar, repository social image |
| [`brandmark-wordmark.svg`](assets/brandmark-wordmark.svg) | Mark above the **Hackbot** wordmark on a 1024 × 1024 tile, sized to survive a circular crop | Profile avatars (X, GitHub, etc.) where a wordmark is wanted |

**Clear space.** Leave at least the height of the top layer around the mark. Do not stretch, rotate, outline, recolour, add effects to it, or place it on a light or busy background without a dark tile.

## The wordmark

The name is written **Hackbot** - one word, capital H, lowercase b. In the dashboard and brand assets it is set in **Sora SemiBold (600)** with tight negative tracking (roughly -0.025em to -0.03em at display sizes). At small sizes it can be plain Sora 600 with slight tightening.

**Tagline**

> **Understand first. Test second. Prove everything.**

Use it as a three-beat sentence with full stops. Do not shorten it to a slogan or add exclamation marks. The one-line description of the product is:

> The open-source autonomous black-box pentesting agent that understands an application before it tests it.

Use "autonomous", not "fully autonomous". Use "black-box" where the testing posture is meant; use "open source" without a hyphen when it is a predicate.

## Typography

| Role | Typeface | Use | Weight and tracking |
| --- | --- | --- | --- |
| **Display** | **Sora** (variable) | Headlines, product name, stage and section titles | 600, tight tracking on large sizes |
| **UI / body** | **Inter** (variable) | Paragraphs, descriptions, labels, table cells | 400–500, 600 for emphasis |
| **Data** | **Geist Mono** (variable) | Eyebrow labels, section numbers, chips, paths, verdict tags, footer lines | 400–500, slightly open tracking on uppercase labels |

Fallbacks, in order: for Sora and Inter, system UI sans (`ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif`); for Geist Mono, `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`.

All three are open-source fonts available from Google Fonts and Fontsource. The SVG assets in this repository embed subsets of Sora, Inter and Geist Mono as WOFF2 data URIs, so they render as designed offline; the HTML diagram viewers use the same embedded fonts. Markdown pages embed 2x PNG copies of the hero and diagrams so GitHub web and mobile render them reliably.

## Palette

The page colour is near-black. Panels are flat surfaces with a 1px hairline. There are no shadows, gradients or glows in flat UI; the only gradients in any asset are subtle radial masks on the background grid of the larger diagrams.

| Token | Hex | Role |
| --- | --- | --- |
| `page` | `#121212` | Page and diagram background |
| `surface` | `#1a1a1a` | Cards and panels |
| `raised` | `#1e1e1e` | Inner tiles, secondary surfaces |
| `raised-2` | `#242424` | Chips, controls, the topmost surface |
| `line` | `#ffffff14` | Hairline border on dark (white at 8%) |
| `line-strong` | `#ffffff29` | Emphasised hairline, dividers (white at 16%) |
| `ink` | `#ffffff` | Primary text |
| `muted` | `#a3a3a3` | Secondary text |
| `dim` | `#737373` | Tertiary text, footer lines, eyebrow labels |
| `verify` | `#22c55e` | Verified; the verifier role |
| `manual` | `#f59e0b` | Needs manual |
| `reject` | `#ef4444` | Rejected |
| `hackbot` | `#60a5fa` | Harness role; Hackbot as the guardrail |
| `brain` | `#c084fc` | LLM brain / driver role |
| `tool` | `#2dd4bf` | Tools and application knowledge role |
| `model` | `#f472b6` | Optional sixth role accent - model endpoints or a highlighted third party |

**Colour is only for roles and verdicts.** Interfaces, text, borders and surfaces stay neutral. A role colour marks who is acting (brain, harness, tools/knowledge, verifier) or what a verdict is (verified, needs manual, rejected). Never use a role or verdict colour decoratively, and never use green for a button or a link.

**Status colours for pills** use the colour at about 12% fill and about 33% border for the tint, with the colour itself for the text and dot - for example a verified pill is `#22c55e` text on `rgba(34,197,94,.08)` with a 1px `rgba(34,197,94,.33)` border. Verdict labels are always accompanied by the word, never by colour alone.

## Shape, line and space

- **Flat.** 1px hairline borders (`line`) on dark surfaces; `line-strong` for emphasis and dividers.
- **Radii.** 12px for large panels and diagram stages, 10px for cards, 8px for tiles and buttons, 6px for chips, fully rounded (999px) for pills. BrandMark is sharp.
- **No shadows, no blur, no glow.** Depth comes from surface value steps (page → surface → raised → raised-2) and hairlines.
- **Arrows** are 1.25–1.5px strokes with small open chevron heads, coloured by the role of the thing being handed over; neutral arrows use `muted`.
- **Spacing** follows a 4px base; 16/24/40/64 for layout rhythm.
- **Uppercase mono labels** carry a small positive tracking (around 0.1em) and are used for section eyebrows, tags and footer metadata - not for body text.

## Diagram language

The larger diagrams (`architecture.svg`, `lifecycle.svg` and their `.html` viewers) follow one system:

- **A 3px segmented accent bar** across the top, left to right: brain purple, harness blue, tools teal, verifier green. It is the only place four colour families sit together.
- **A faint grid** behind everything, masked to fade toward the edges (white at about 3.5% opacity).
- **A header** with BrandMark, the Sora wordmark, a muted subtitle, a `DESIGN PREVIEW · NO CODE YET` pill on the right, and a 1px rule.
- **A Sora headline** stating the idea (for example "One agent loop. Guardrails everywhere else.") followed by one or two lines of Inter explaining it, and a mono path to the matching document (`docs/architecture.md`, `docs/lifecycle.md`).
- **Numbered sections** in mono uppercase with open tracking (`01 — OPERATOR SURFACES`).
- **Panels** in `surface` with `line` hairline borders; role-coloured 3px spine on the inside left edge of each major panel (brain purple, harness blue, tools teal, verifier green), and a small coloured dot before the panel title.
- **Chips** in `raised-2` with mono 500 text for concrete items: tools, dossier sections.
- **Verdict pills** for verified, needs manual, rejected - always with their label.
- **A footer** with the small mark, the diagram name, a legend where it helps, and the file path.
- **Colour never carries meaning alone.** Every panel, stage and verdict is named in text as well as coloured.

The **lifecycle** diagram adds stage cards (number, role, Sora stage name, description, "In practice" bullets with role-coloured dots, and an exit line preceded by an arrow) and a teal return loop labelled "what was learned feeds the next pass", plus a bottom track for the persistent dossier.

Do not add new diagram elements in other colours, use emoji as icons, or put logos or screenshots from third-party products into Hackbot diagrams.

## Voice

Written and drawn Hackbot should sound like a mature engineer explaining their work to a peer.

- **Direct and specific.** Name the mechanism. "Out-of-scope hosts are refused before a socket opens" beats "military-grade security".
- **Calm.** No hype, no slogans, no all-caps urgency, no emoji, no "revolutionary", "game-changing", "fully autonomous", "zero false positives".
- **Honest about limits.** Say what is planned, what is probabilistic and what is not claimed. Use status words precisely: built, next, planned, never.
- **Respectful of the reader and the target.** Do not dunk on other tools. Name the trade-off and move on.
- **Concrete nouns.** The brain, the harness, the verifier, the chokepoint, the dossier, the vault, the gates. Use them consistently: the *harness* guards, the *verifier* decides, the *model* drives.
- **Sentence case** for headings and labels - except mono eyebrows and the wordmark, which are uppercase.
- **Punctuation.** A spaced hyphen is fine for an aside; plain commas and full stops are preferred when they read more naturally. Use "→" only in navigation or flow notation.

## Assets in this repository

| File | Size / format | Notes |
| --- | --- | --- |
| [`hero.png`](assets/hero.png) | 2880 × 720 PNG, under 1 MB | Rasterised 2x copy displayed in the root README |
| [`hero.svg`](assets/hero.svg) | 1440 × 360 SVG | Repository hero original: mark, wordmark, tagline, three verdict pills, status line |
| [`social-card.svg`](assets/social-card.svg) | 1200 × 630 SVG | Open Graph / social preview card |
| [`social-card.png`](assets/social-card.png) | 1800 × 945 PNG, under 1 MB | Rasterised copy for GitHub's repository social preview, which does not accept SVG |
| [`brandmark.svg`](assets/brandmark.svg) | 512 × 512 SVG, transparent | Mark only, white layers |
| [`brandmark-tile.svg`](assets/brandmark-tile.svg) | 1024 × 1024 SVG | Mark on `#121212` tile |
| [`brandmark-wordmark.svg`](assets/brandmark-wordmark.svg) | 1024 × 1024 SVG | Mark above wordmark on `#121212`; circular-crop safe |
| [`architecture.png`](assets/architecture.png) | 3200 × 2340 PNG, under 1 MB | Rasterised 2x copy displayed in Markdown |
| [`architecture.svg`](assets/architecture.svg) | 1600 × 1170 SVG | Architecture at a glance; static, self-contained original |
| [`architecture.html`](assets/architecture.html) | self-contained HTML | Zoomable architecture diagram with notes and links |
| [`lifecycle.png`](assets/lifecycle.png) | 3200 × 1696 PNG, under 1 MB | Rasterised 2x copy displayed in Markdown |
| [`lifecycle.svg`](assets/lifecycle.svg) | 1600 × 848 SVG | Six-stage lifecycle; static, self-contained original |
| [`lifecycle.html`](assets/lifecycle.html) | self-contained HTML | Zoomable lifecycle diagram with notes and links |

**Embedding in Markdown**

```html
<p align="center">
  <img src="docs/assets/hero.png" alt="Hackbot - Understand first. Test second. Prove everything." width="100%">
</p>
```

Use the SVG's `<title>` and `<desc>` from its source (or the alt text in this document) for alt text, and embed the PNG copy in Markdown so it renders across GitHub web, mobile and other renderers. Every diagram must have a text description nearby when it is used in a page; none of the docs rely on an image alone.

**Editing assets.** The SVGs are hand-built and deterministic. To change one, edit its geometry and copy directly - do not rasterise, trace or re-export through a design tool that rewrites IDs, strips title/description or embeds different fonts. After editing, render at native size and check that paragraphs still fit, no chevron collides with a card, and font embedding still covers every glyph in the new text. Then regenerate the 2x PNG copies from the SVGs (hero 2880 × 720, architecture 3200 × 2340, lifecycle 3200 × 1696) and keep each under 1 MB.

## What not to do

- Do not recolour the mark, tint it with a role colour, or place it on a light background without a dark tile.
- Do not use gradients, drop shadows, glass blur or neon glows.
- Do not use role or verdict colours for decoration, headings or buttons.
- Do not set the wordmark in another typeface or write it as "HackBot", "Hack Bot" or "hackbot".
- Do not add a mascot, emoji, icon pack or third-party logo to brand assets or diagrams.
- Do not imply endorsement by Hackbot or its maintainers when using the mark, and do not use it as the name or icon of a modified fork in a way that confuses people about what they are running.

## Related

- [Documentation index](README.md)
- [Vision and principles](vision.md) - the voice in long form
- [Architecture](architecture.md) · [Lifecycle](lifecycle.md) - the diagrams in context
