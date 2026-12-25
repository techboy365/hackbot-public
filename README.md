<p align="center">
  <img src="docs/assets/hero.png" alt="Hackbot - Understand first. Test second. Prove everything." width="100%">
</p>

<h1 align="center">Hackbot</h1>

<p align="center">
  <strong>The open-source autonomous black-box pentesting agent.</strong><br>
  It understands an application before it tests it, hunts inside an authorized scope, and proves every finding with independent evidence.
</p>

<p align="center">
  <a href="docs/vision.md">Vision</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/security-model.md">Security</a> ·
  <a href="docs/lifecycle.md">How it works</a> ·
  <a href="docs/roadmap.md">Roadmap</a> ·
  <a href="docs/faq.md">FAQ</a> ·
  <a href="docs/README.md">All docs</a>
</p>

<p align="center">
  <img alt="Status: design preview" src="https://img.shields.io/badge/status-design_preview-737373?style=flat-square">
  <img alt="Code: coming soon" src="https://img.shields.io/badge/code-coming_soon-60a5fa?style=flat-square">
  <img alt="License: open core, planned" src="https://img.shields.io/badge/license-open_core_(planned)-2dd4bf?style=flat-square">
  <img alt="Model: any OpenAI-compatible endpoint" src="https://img.shields.io/badge/model-any_OpenAI--compatible-c084fc?style=flat-square">
</p>

> **Design preview.** This repository holds Hackbot's design package only: the docs, diagrams and brand assets. There is no application code here yet - the source is being prepared for release. Everything below describes the product being built; wherever something is planned rather than built, the docs say so.

Hackbot is an autonomous black-box pentesting agent for web applications and networks. You give it a scope you are authorized to test. It signs up for a test account through a real browser, maps how the application actually works, plans and runs its own tests, and reports only what independent evidence confirms. Every probe passes through one scope chokepoint, every credential is sealed in an encrypted vault, and every stage writes to a persistent per-scope dossier that survives restarts and later runs.

Scanners are good at breadth: firing known signatures at everything on a list. Hackbot is built for the work scanners cannot do - the deep, patient, context-heavy testing a senior pentester does when they learn the product first: its roles, journeys, workflows, business rules and invariants, and the places where they break.

> **Understand first. Test second. Prove everything.**

## Why Hackbot

- **Scanners spray. Hackbot understands.** A scanner asks "does any endpoint look like a known template?" Hackbot builds a model of the application first: components, journeys, registration, authentication, authorization, workflows, controls, invariants and open questions - each entry carrying confidence, provenance, evidence and freshness. Tests come from that model, not from a payload list.

- **One agent loop, not a scan pipeline.** The LLM is both the brain and the driver. It decides what to investigate next and calls typed tools directly; results come back to it as the next message. Hackbot is the harness around it: scope, policy, budgets, redaction, evidence capture, audit and the kill switch. There is no hidden scripted phase pipeline choosing the agenda, and no per-step approval ceremony for normal in-scope work.

- **Scope is enforced, not requested.** Every request - browser, HTTP client or external CLI - leaves through one chokepoint with a per-scope allowlist, rate limits and an audit line. Out-of-scope hosts are refused before a socket opens. No ownership attestation, no run.

- **Evidence outranks assertion.** A tool call returning 200 never becomes a bug. An independent verifier replays the evidence through gates (reproducible, differential, out-of-band, ownership, impact, novelty) and owns every verdict. The model cannot mark its own work verified.

- **No evasion. Ever.** Hackbot does not bypass WAFs, CAPTCHAs or bot controls - it classifies them, backs off, and either asks you or reports. Named `never` rules cover WAF evasion, credential stuffing, password spraying, mass exploitation, brute force, DoS and internet-wide scanning.

- **Honest about what it found - and what it didn't.** We never claim zero false positives: no tool can promise that, and bug hunting is probabilistic. What Hackbot promises is zero unverified findings presented as bugs. Ambiguous signals go to a needs-manual queue; rejected noise never enters a report; a clean scope is reported as clean, with its coverage gaps shown.

- **Local-first and model-agnostic.** Hackbot needs no Hackbot-operated service to run. State, browser, vault and dashboard stay on your machine; the dashboard binds to loopback only; model calls go only to the OpenAI-compatible endpoint you configure, and a remote endpoint needs your explicit permission. A local model is the default posture for private programs.

- **It remembers.** The per-scope dossier, encrypted vault, unified auth state and failure memory carry across compaction, checkpoints, restarts and later runs. Failed actions are classified so they are not blindly repeated; stale facts are flagged for revalidation instead of being trusted forever.

## How it works at a glance

```text
                    You: scope file + ownership attestation
                                    │
                                    ▼
 ┌───────────────────────────────────────────────────────────────────────┐
 │  Agent loop · one scope · resumable                                   │
 │                                                                       │
 │   LLM brain / driver  ──── typed tool call ───▶  Harness guardrails   │
 │   reads scope, dossier,                          scope chokepoint      │
 │   auth state, last results                       policy · budgets      │
 │   decides the next test                          redaction · evidence  │
 │   ────────────────◀──── result, next message ──  audit · kill switch  │
 │                                                  human tasks           │
 └───────────────────────────────────────────────────────────────────────┘
        │                       │                          │
        ▼                       ▼                          ▼
  Application knowledge   Encrypted vault &         Independent verifier
  (per-scope dossier)     unified auth state          six gates in order
  + failure learning                                  verified · needs manual
                                                      rejected (never reported)
```

<p align="center">
  <a href="docs/architecture.md"><img src="docs/assets/architecture.png" alt="Hackbot architecture at a glance: one agent loop, harness guardrails, application knowledge, verification gate" width="100%"></a>
</p>

<p align="center"><sub>Zoomable diagram (HTML - download or clone to open in a browser): <a href="docs/assets/architecture.html">architecture.html</a> · <a href="docs/assets/lifecycle.html">lifecycle.html</a> · <a href="docs/architecture.md">read the architecture</a></sub></p>

- **The brain drives.** Any OpenAI-compatible model reads a bounded, redacted view of the scope, the app dossier and the latest results, thinks in the open (its reasoning streams to the live feed), and calls typed tools one step at a time: browser, HTTP, recon CLI, Docker sandbox, knowledge cards, memory, ask a human. For larger jobs it can delegate narrow subtasks to specialist contexts that share the same scope, gateway and evidence rules.

- **The harness guards.** A sealed tool catalog, policy engine, scope chokepoint and egress proxy, rate limits and budgets, secret redaction, evidence capture, audit trail, kill switch and human-task cards. It is silent during normal work and speaks only when it blocks a call (with a plain reason the model can read) or asks you something.

- **Knowledge compounds.** Every observation, signup flow, login, workflow, control and failure feeds the assessment's knowledge base. Entries are scoped to one assessment: alpha knowledge is never visible to beta.

- **Verification is independent.** Only replay-backed evidence becomes a finding. Ambiguous signals become labelled leads for a human. Rejected candidates stay in the record as rejected and never enter a report.

## The lifecycle

<p align="center">
  <a href="docs/lifecycle.md"><img src="docs/assets/lifecycle.png" alt="Hackbot lifecycle: Register, Authenticate, Understand, Test, Verify, Learn - one continuous loop with a persistent per-scope dossier" width="100%"></a>
</p>

| # | Stage | What happens | What it leaves behind |
| --- | --- | --- | --- |
| 01 | **Register** | Hackbot creates a test account in-scope through the real browser. It asks you only for what it genuinely cannot supply - real email, phone, an OTP. | A working account, credentials sealed in the encrypted vault |
| 02 | **Authenticate** | It maps login, sessions, roles and permissions, and reconciles every account into one authoritative auth state. | Unified per-account auth state mirrored into the dossier |
| 03 | **Understand** | It builds the app dossier first, and keeps refining it while testing: flows, rules, invariants, controls, open questions. | Assessment-scoped knowledge with provenance and freshness |
| 04 | **Test** | One hypothesis, one safe action, one falsifier per step. Canary proofs, not customer data. Everything crosses the scope chokepoint. | Candidates with replayable evidence |
| 05 | **Verify** | The independent gate replays the evidence through six checks in order. The first failure ends the candidate. | Verified finding, needs-manual lead, or rejected noise |
| 06 | **Learn** | Failures are classified and blocked from blind retry; stale facts are revalidated; lessons are written back. | A sharper next pass, in this run or a later one |

[Read the full lifecycle walkthrough →](docs/lifecycle.md)

## Trust and safety

- **Authorized targets only.** A scope file lists domains, wildcards, URLs, IPs and CIDRs plus exclusions, program rules and an ownership attestation. Without an attestation a run refuses to start; if the scope drifts, it stops.
- **Enforced on the wire.** Browser traffic, built-in HTTP and external CLI adapters all pass through the scope chokepoint: allowlist, rate limits, redirect and host re-checks, an audit line per request and an outbound log.
- **Read-only by default.** State-changing tests sit behind explicit flags, run only on accounts Hackbot created, use canary objects rather than real user data, and revert where possible.
- **No WAF, CAPTCHA or control evasion.** A challenge is classified and backed off. Hackbot never retries harder or tries to slip past a control.
- **Evidence-verified findings.** Tool success is never vulnerability evidence. Only the independent verifier writes a status, from replayable evidence. The model cannot certify its own work.
- **No zero-false-positive claims.** Zero unverified findings presented as bugs; false positives are measured on safe controls in the practice range; coverage gaps are shown, not hidden.
- **Secrets stay sealed.** Test credentials, sessions and TOTP seeds live in an encrypted vault, separate from knowledge, and never appear in prompts, reports, logs or the live feed.
- **A kill switch you can reach.** A `STOP` kill switch and per-scope stop are checked before every request; removing it resumes where the run left off.
- **Local-first.** No Hackbot-operated service is required. Your state, browser and dashboard stay on your machine; a remote model endpoint must be saved with explicit permission.

[Read the security and scope model →](docs/security-model.md)

## What makes it different

| | Scanner suites | LLM wrapper agents | Manual pentest | **Hackbot** |
| --- | --- | --- | --- | --- |
| Starting point | Signature and template list | A prompt and a tool bag | The tester's understanding | A persistent model of the app |
| Memory | None | Per chat, if any | In the tester's head | Per-scope dossier across runs |
| Scope | Config filter | Prompt instruction | Contract, human judgement | Attestation + enforced chokepoint + audit |
| Proof | Template match | The model's opinion | Human judgement | Independent six-gate replay |
| Failure | Re-runs the same noise | Often repeats itself | Learns over weeks | Classified, blocked from blind retry, fed back |
| Evasion | Optional modules | Common | Tester's choice | Never |

Scanners remain useful for what they are good at. Hackbot is built for the depth scanners cannot reach and for the discipline autonomous agents usually lack.

## Status and coming next

The repository is at **Phase 0 - design preview**. The engine exists as a working private build and is being hardened and prepared for a clean open-source release; nothing in this repository is runnable application code yet.

| Phase | Focus | Status |
| --- | --- | --- |
| **0 · Design preview** | Publish the design, brand and docs for review | **Now** - this repository |
| **1 · Open-source core** | Engine, CLI, harness, verifier, local dashboard; license and governance finalized | Next |
| **2 · Application understanding** | Knowledge base, encrypted vault, unified auth state, failure learning, faster onboarding | Next |
| **3 · Depth and parity** | Bug-class matrix, business-logic reasoning, chains, technique discovery, public benchmark and practice range | Later |
| **4 · Scale and teams** | Multi-scope scheduling, review queue, report exports, richer alerting | Later |
| **5 · Hosted platform** | Paid managed Hackbot for teams on top of the open core; self-hosting stays free and first-class | Planned |

Phases are gated by exit criteria, not dates. Details, exit criteria and non-goals: [docs/roadmap.md](docs/roadmap.md).

### What lives in this repository today

| Path | What it is |
| --- | --- |
| `README.md` | This page |
| `docs/` | The design package: vision, architecture, security model, lifecycle, roadmap, FAQ, governance, license direction, brand |
| `docs/assets/` | Branded SVG diagrams with PNG copies, interactive HTML diagram views, hero and social card, brand marks |
| `SECURITY.md` | How to report a vulnerability in Hackbot (and what is out of scope) |
| `CONTRIBUTING.md` | Contribution status now, pointing to the governance placeholder |

There is no install command yet. When the source lands in Phase 1, this README will carry install, configuration and first-run sections in place of this note.

## Documentation

| Document | What it covers |
| --- | --- |
| [docs/vision.md](docs/vision.md) | Why Hackbot exists, the 30-year-pentester standard, the principles, what it is not, where it is going |
| [docs/architecture.md](docs/architecture.md) | The brain and harness, typed tools, knowledge base, encrypted vault, unified auth state, failure learning, verification gate, storage, isolation |
| [docs/security-model.md](docs/security-model.md) | Authorization, scope enforcement, policy matrix, proof without harm, kill switch, secrets, human-in-the-loop, honest claims |
| [docs/lifecycle.md](docs/lifecycle.md) | Register → Authenticate → Understand → Test → Verify → Learn, stage by stage |
| [docs/roadmap.md](docs/roadmap.md) | Phases, exit criteria, cross-phase commitments |
| [docs/faq.md](docs/faq.md) | Short answers to the questions people actually ask |
| [docs/governance.md](docs/governance.md) | Governance and contribution model (placeholder until source release) |
| [docs/license.md](docs/license.md) | Open-core direction; not final legal terms |
| [docs/brand.md](docs/brand.md) | BrandMark, wordmark, type, palette, diagram language, voice |
| [docs/README.md](docs/README.md) | Documentation index and maintenance rules |

## FAQ

**Can I run Hackbot today?** Not from this repository - it is the design package. The working build is private and the public source release is Phase 1 ([roadmap](docs/roadmap.md)).

**Is Hackbot free?** The direction is open core: the engine, CLI, verifier and local dashboard will be open source and self-hostable. A paid hosted platform for teams is planned to fund the work. Final license terms will be published with the source ([license direction](docs/license.md)).

**Does Hackbot guarantee it will find bugs - or zero false positives?** No, and it never claims either. Bug hunting is probabilistic. Hackbot maximizes odds through understanding, full bug-class coverage and independent verification. What it does promise: zero unverified findings presented as bugs, and clean results reported honestly with coverage gaps.

**What counts as a "verified" finding?** Evidence that survives independent replay: reproducible, different from a control, and passing out-of-band, ownership, impact and novelty checks where they apply. Signals that look real but need judgement go to a labelled needs-manual queue instead.

**Does it bypass WAFs or CAPTCHAs?** Never. It detects and classifies a control, backs off, and asks you if a human step is needed. Evasion is a named `never` rule.

**Where does my data go?** Nowhere by default. Hackbot runs on your machine, stores state locally, binds its dashboard to loopback, and talks only to the model endpoint you configure - a local model for private programs, a remote one only with your explicit permission.

[All questions →](docs/faq.md)

## Brand

Hackbot's identity is restrained on purpose: the three-layer **BrandMark** from the product dashboard, **Sora** for display, **Inter** for interface text and **Geist Mono** for data, on a flat `#121212` dark palette with 1px hairlines. Colour is reserved for meaning: role colours say who is acting (brain, harness, tools, verifier) and verdict colours say what a finding is (verified, needs manual, rejected). No shadows, gradients or glows.

Assets in `docs/assets/`: [brandmark.svg](docs/assets/brandmark.svg) · [brandmark-tile.svg](docs/assets/brandmark-tile.svg) · [brandmark-wordmark.svg](docs/assets/brandmark-wordmark.svg) · [hero.png](docs/assets/hero.png) · [hero.svg](docs/assets/hero.svg) · [architecture.png](docs/assets/architecture.png) · [architecture.svg](docs/assets/architecture.svg) · [architecture.html](docs/assets/architecture.html) · [lifecycle.png](docs/assets/lifecycle.png) · [lifecycle.svg](docs/assets/lifecycle.svg) · [lifecycle.html](docs/assets/lifecycle.html) · [social-card.svg](docs/assets/social-card.svg) · [social-card.png](docs/assets/social-card.png)

Usage rules and palette values: [docs/brand.md](docs/brand.md).

## Security

Report vulnerabilities in Hackbot itself privately - not as a public issue. See [SECURITY.md](SECURITY.md). Using Hackbot against systems you do not own or have written permission to test is prohibited and is not a vulnerability in Hackbot.

## Contributing

The repository is in design preview, so no code contributions are accepted yet. When the source opens, contribution rules, the governance model and the RFC path for major changes will be published: [docs/governance.md](docs/governance.md) is the placeholder, and [CONTRIBUTING.md](CONTRIBUTING.md) says what applies today.

## License

Open-core direction: the planned open-source core (engine, harness, verifier, CLI, local dashboard) will be self-hostable, with a paid hosted platform for teams planned on top. No final license has been chosen or published yet, and nothing here is legal advice - final terms ship with the source in a `LICENSE` file. Details: [docs/license.md](docs/license.md).
