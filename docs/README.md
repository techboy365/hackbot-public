# Hackbot documentation

Hackbot is an open-source autonomous black-box pentesting agent. It understands an application before it tests it, hunts inside an authorized scope, and proves every finding with independent evidence.

> **Status: design preview.** This repository holds the design package only - docs, diagrams and brand. There is no application code here yet. See [roadmap.md](roadmap.md) for what ships when, and what "done" means for each phase.

If you are new, read in this order: [vision](vision.md) → [architecture](architecture.md) → [security model](security-model.md) → [lifecycle](lifecycle.md) → [roadmap](roadmap.md).

## Start here

| Read this | Time | You will learn |
| --- | --- | --- |
| [Why Hackbot exists](vision.md) | 5 min | Why scanners plateau, the senior-pentester standard, the nine principles, what Hackbot refuses to be |
| [FAQ](faq.md) | 4 min | Run-ability, pricing direction, model support, honesty, troubleshooting |
| [Roadmap](roadmap.md) | 5 min | Six phases with readiness gates, what is built vs planned, cross-phase commitments |

## Mental model

Three sentences are enough to navigate every document:

1. **The model is the brain and the driver.** It reads the scope, the app dossier and the latest results, decides what to test next, and calls typed tools directly. Its reasoning is shown live.
2. **The harness is the boundary.** Scope chokepoint, policy, budgets, redaction, evidence, audit and the kill switch sit around the model. The harness blocks only out-of-scope or forbidden calls, and says why.
3. **The verifier is the judge.** A separate gate replays evidence through six checks. The model cannot mark its own work as a bug. Verified and needs-manual are reportable; rejected never enters a report.

Everything else in these docs is detail hanging off those three sentences.

## Documentation map

| Document | What it covers | Read it when you want to… |
| --- | --- | --- |
| [Vision](vision.md) | Mission, the problem, the standard, principles, what Hackbot is not, where it is going | Understand why the product is shaped this way |
| [Architecture](architecture.md) | Operator surfaces, the agent loop, harness guardrails, application knowledge, vault, auth state, failure learning, verification gate, tools, storage, isolation | Know how the parts fit and where state lives |
| [Lifecycle](lifecycle.md) | Register → Authenticate → Understand → Test → Verify → Learn, stage by stage | Picture a run from scope file to report |
| [Security and scope model](security-model.md) | Authorization, scope file, enforcement, policy matrix, proof without harm, kill switch, secrets, human-in-the-loop, honest claims | Decide whether it is safe to point at a program - or to try to break it |
| [Roadmap](roadmap.md) | Phases 0–5, exit criteria, cross-phase commitments, non-goals | Know what is next and what "done" means |
| [FAQ](faq.md) | Direct answers to common and hard questions | Get a straight answer without reading five pages |
| [Governance](governance.md) | How decisions will be made, RFC path, contribution model - a placeholder until source release | Understand who decides and how to take part |
| [Licence direction](license.md) | Open core + planned hosted platform, what is not decided, what is not legal advice | Understand what will be open and what may be paid |
| [Brand](brand.md) | BrandMark, wordmark, Sora / Inter / Geist Mono, palette, diagram language, voice and usage rules | Use Hackbot's identity correctly |

## Diagrams

Every diagram is hand-built for this repository, follows the brand in [brand.md](brand.md), and is embedded in the SVGs so it renders identically offline. The HTML pages are self-contained zoomable viewers.

| Diagram | Static (embeds in any markdown) | Interactive | Used in |
| --- | --- | --- | --- |
| Architecture at a glance | [architecture.png](assets/architecture.png) · [architecture.svg](assets/architecture.svg) | [architecture.html](assets/architecture.html) | [Architecture § at a glance](architecture.md#architecture-at-a-glance), root README |
| Lifecycle at a glance | [lifecycle.png](assets/lifecycle.png) · [lifecycle.svg](assets/lifecycle.svg) | [lifecycle.html](assets/lifecycle.html) | [Lifecycle](lifecycle.md#lifecycle-at-a-glance), root README |
| Hero | [hero.png](assets/hero.png) · [hero.svg](assets/hero.svg) | - | Root README |
| Social card | [social-card.svg](assets/social-card.svg) · [social-card.png](assets/social-card.png) (1800 × 945) | - | Open Graph / social preview (GitHub accepts PNG, not SVG) |
| BrandMark | [brandmark.svg](assets/brandmark.svg) · [brandmark-tile.svg](assets/brandmark-tile.svg) | - | [Brand](brand.md) |
| BrandMark + wordmark (avatar) | [brandmark-wordmark.svg](assets/brandmark-wordmark.svg) | - | Social avatars |

**Viewing the interactive diagrams.** Open `docs/assets/architecture.html` or `lifecycle.html` in any modern browser - no server, no network, no build step. GitHub shows the source of an HTML file rather than running it: download the file (or clone the repository) and open it locally. Use `+`, `-` and `0` (or the toolbar buttons) to zoom; the stage scrolls when zoomed. To print, use the browser's print command: the toolbar and notes are hidden and the diagram fits the page. Prefer a static image or GitHub's rendering? Use the PNG in the column beside it - it is rasterised from the SVG at 2x with the same embedded fonts and looks identical. The SVG and HTML viewer remain downloadable originals.

## Conventions used in these docs

- **Status words are precise.** *Built* means it exists in the private build. *Next* means the current focus. *Planned* means designed but not built. *Not planned* means we have decided not to do it. If a sentence has no label and describes engine behaviour, it describes what the design requires.
- **"Never" and "always" are only used where the harness enforces it.** For example, the chokepoint always refuses a host outside scope; Hackbot never bypasses a WAF. Where something is probabilistic - like finding a bug - the docs say so.
- **Verdicts have fixed names.** *Verified*, *needs manual* and *rejected* mean exactly what [Architecture § Verification](architecture.md#independent-verification) defines. Do not use "false positive" as a synonym for rejected.
- **No dates in the roadmap.** Phases end at gates, not calendar dates.
- **Relative links only.** Every link resolves inside the repository; the docs do not depend on any Hackbot-operated site.

## How these docs are maintained

- One idea per section, written for a smart reader who has not seen the code.
- A diagram, table or worked example where it removes a paragraph of prose.
- Claims are tied to a mechanism. If a claim cannot point to how it is enforced, it is softened to what is true.
- When the source is released, each document will name the modules and tests that make its claims checkable, and a docs check will keep links and facts from drifting.
- Security-relevant corrections are made in the same pull request that changes the behaviour, never in a follow-up.

## Repository layout

```text
.
├── README.md                 project front page
├── SECURITY.md               vulnerability disclosure policy
├── CONTRIBUTING.md           what applies today; what will apply when source opens
└── docs/
    ├── README.md             this page
    ├── vision.md             why Hackbot exists
    ├── architecture.md       how it is put together
    ├── security-model.md     authorization, scope, policy, secrets, honesty
    ├── lifecycle.md          the six stages in detail
    ├── roadmap.md            phases and exit criteria
    ├── faq.md                short answers
    ├── governance.md         placeholder until source release
    ├── license.md            open-core direction
    ├── brand.md              identity, palette, diagrams, voice
    └── assets/               branded SVGs, PNG copies and HTML diagram viewers
```

The application source tree will be added in [Phase 1](roadmap.md#phase-1--open-source-core) and this layout will be updated with it.
