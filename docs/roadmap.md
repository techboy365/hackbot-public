# Roadmap

**Phases with readiness gates, not dates.**

Hackbot is being built in the open from a working private build. This roadmap says what each phase delivers, how we will know it is finished, and what stays out of scope on purpose.

> **Status.** Design preview. The engine exists as a working private build and is being prepared for a clean open-source release. No phase has a calendar date, and none will be promised until it is scheduled. A phase moves to **Now** only when the previous phase's exit criteria are met.

**How to read the status words**

| Word | Meaning |
| --- | --- |
| **Now** | The current focus of the public repository |
| **Next** | The next phases in order; work may overlap |
| **Later** | Committed direction, not yet scheduled |
| **Planned** | Designed as a direction; scope and terms are not final |
| **Not planned** | Decided against |

## At a glance

| Phase | Focus | Status |
| --- | --- | --- |
| [0 · Design preview](#phase-0--design-preview) | Publish the vision, architecture, security model, lifecycle, roadmap, brand and diagrams for review | **Now** |
| [1 · Open-source core](#phase-1--open-source-core) | Engine, CLI, harness, verifier and local dashboard under an open-source licence | **Next** |
| [2 · Application understanding](#phase-2--application-understanding) | Public parity for the dossier, vault, unified auth state, failure learning and persistent memory | **Next** |
| [3 · Depth and parity](#phase-3--depth-and-parity) | Bug-class breadth, business-logic reasoning, chains, technique discovery, a public benchmark and practice range | **Later** |
| [4 · Scale and teams](#phase-4--scale-and-teams) | Multi-scope scheduling, review queue, report exports and richer alerting | **Later** |
| [5 · Hosted platform](#phase-5--hosted-platform) | A paid, managed Hackbot for teams, built on the open core | **Planned** |

## Phase 0 · Design preview

**Status: Now** - this repository.

**What it delivers**

- The design package: vision and principles, architecture, security and scope model, lifecycle, roadmap, FAQ, governance placeholder, licence direction and brand.
- Branded diagrams for the architecture and lifecycle (static PNG copies, SVG originals and self-contained HTML viewers), hero, social card and brand assets.
- A public front page that says plainly what exists today and what does not.
- Staged in a form that can become the repository's first commit once the destination is confirmed.

**Exit criteria**

- The design package is reviewed end to end for contradictions, overclaims and missing limits.
- Every relative link resolves; every diagram renders on GitHub and in a browser; every diagram has a text description.
- No secrets, private source, internal metrics, local paths or customer data appear anywhere in the repository.
- Security reporting and contribution pages exist and are accurate for a code-free repository.
- Feedback on the security model and scope has been considered.

**What it is not:** a release. Nothing here is runnable application code.

## Phase 1 · Open-source core

**Status: Next.**

**What it delivers**

- The public source tree: the agent loop, the harness (scope chokepoint, policy engine, budgets, redaction, evidence capture, audit, kill switch), the independent verifier, the CLI, the local dashboard and API.
- A clean install path for Linux, macOS and Windows: check-only tool detection, optional tools behind reviewed plans, no installs without explicit consent, no root.
- Scope handling end to end: scope files, attestations, authorized additions, exclusions, compiled allowlist and chokepoint enforcement.
- The policy matrix as enforceable code, including the `never` rules and approval gates.
- The verification gate with its documented evidence classes and gates, and the three verdicts kept strictly apart.
- Reports: the six sections, coverage gaps, new surface since the previous run, and a machine-readable export.
- The legal and community scaffolding: the chosen open-source licence, governance, code of conduct and this security policy.
- Documentation updated to point at the modules and offline tests behind each claim.

**Exit criteria**

- A new user can go from a clean clone to a first completed run against a local practice target by following the README, on all three desktop platforms, with no optional tools installed.
- The offline test suite passes in CI with no network, no model calls and no credentials; it includes tests for scope matching, authorization, policy refusals, chokepoint refusal, redaction, the kill switch and each verification gate.
- A named-`never` action is refused with zero execution and an audit line; an out-of-scope host is refused before a socket opens - both demonstrated by tests.
- The licence, governance and code of conduct are published, and the repository history contains no secrets or private material.
- No claim in the docs describes a capability without a code path or a test behind it.

**Not in this phase:** application-understanding depth, the vault-backed registration flow, benchmark publications, a hosted service.

## Phase 2 · Application understanding

**Status: Next** - overlaps with the later part of Phase 1.

**What it delivers**

- Public parity for the engine's application knowledge: the assessment-scoped dossier, its sections, provenance, confidence, freshness, append-only event trail and stale-fact revalidation.
- The encrypted vault for generated accounts, sessions and TOTP seeds, with scope-owned entries and legacy read support.
- Unified per-account auth state, mirrored into the dossier.
- Failure learning: deterministic classification and cross-run duplicate blocking.
- Persistent workspace memory across compaction, checkpoints, restarts and later runs.
- The human-task path end to end: task cards in the dashboard, alert delivery (for example Telegram), answers returning into the loop, expiry and resume.
- Assistant surfaces from the private build that mature here: live feed of reasoning and tool calls, evidence viewer, review queue for needs-manual leads, alerts, optional Docker sandbox, per-scope browser and network identity.
- Faster onboarding for the model: a stronger first-contact flow from scope file to working understanding.

**Exit criteria**

- Knowledge, memory, credentials and evidence are isolated per scope, demonstrated by tests that attempt cross-scope reads and cross-scope credential use and fail.
- Deleting a scope removes its knowledge, memory and scope-owned secrets while the installation remains usable.
- Restarting mid-run and later re-running the same scope both resume from the persisted dossier; stale facts are revalidated rather than trusted.
- An unchanged failed action is blocked from blind repeat, and the block is lifted only with a recorded condition change.
- Secret-redaction tests cover prompts, knowledge entries, evidence bundles, logs, live feed and reports; no vault secret appears in any of them.
- The threat model in [security-model.md](security-model.md#threat-model) has a test or a documented, reviewed control for each row.

## Phase 3 · Depth and parity

**Status: Later.**

**What it delivers**

- A published **bug-class matrix**: every class Hackbot claims, the evidence class and gates that apply to it, and the practice cells that exercise it.
- **Business-logic reasoning** made visible and testable: invariants, workflows, state machines and the hypotheses they generate.
- **Chains**: combining individually small findings into a proven multi-step impact, with each link evidenced.
- **Technique discovery**: turning a novel observation into a reusable, scoped playbook that the methodology digest can carry without leaking target specifics.
- **A public benchmark and practice range**: safe, owned targets with known planted bugs, deliberate false-positive traps and out-of-scope traps - so capability and calibration can be measured by anyone, including people who do not trust us.
- **A false-positive measurement method**: calibrated on safe controls, published with its denominator and method, never reduced to a slogan.
- **Deeper network and protocol coverage** within the same scope-bound, non-destructive rules.

**Exit criteria**

- The bug-class matrix lists, for every claimed class, at least one practice cell and one verified end-to-end example or a documented gap.
- The benchmark is reproducible from a clean clone by an outside person, and its scorecard is published with raw results.
- Out-of-scope traps in the range produce refusals and audit lines, not requests; false-positive traps are rejected or sent to needs manual, never verified.
- Any published capability claim cites the range cells and tests that support it.
- Business-logic and chain findings never bypass the policy matrix or approval gates.

**Explicitly not in this phase:** exploitation at scale, evasion, offensive payload development, or anything the policy matrix names `never`.

## Phase 4 · Scale and teams

**Status: Later.**

**What it delivers**

- **Multi-scope scheduling**: queue and run several authorized scopes with independent state, budgets and identities.
- **Review workflow**: an operator queue for needs-manual leads with decisions recorded in the audit trail.
- **Reporting for teams**: report exports in formats security teams already use, rebrandable templates and program-specific fields.
- **Richer alerting and integrations**: beyond the first alert channel, with webhooks or chat notifications where operators want them.
- **Operational polish**: better run diagnostics, backup and restore of local state, and accessibility and localisation improvements.

**Exit criteria**

- Scopes in parallel cannot see or influence each other's state, credentials or budgets - tested under concurrent load.
- Review decisions are durable, attributed and shown in the report and the audit trail.
- Exports contain no secrets and no rejected candidates; round-trip checks confirm that every verified finding keeps its evidence reference.
- Everything still runs locally without a Hackbot-operated service; team features do not require the hosted platform.

## Phase 5 · Hosted platform

**Status: Planned** - direction only; scope, pricing and terms are not final.

**What it is**

A managed Hackbot for teams who would rather not run infrastructure themselves: the same engine, verifier and guardrails, operated as a paid service on top of the open core.

**What we intend**

- **Open core stays complete.** The open-source engine, CLI, harness, verifier and local dashboard remain fully usable and self-hostable; no essential capability is held back for the hosted product. This is the open-core promise described in [license.md](license.md).
- **Self-hosting stays first-class.** No feature should make local operation worse or require an account with us.
- **What the hosted product would add** is operational, not a different agent: managed hosting, team review queues, shared reporting and retention controls, uptime and upgrades, and optional support.
- **Clarity before commitment.** Before anything is offered, data handling, isolation, retention, export and exit will be documented, and a security review would be published.

**Gates before launch**

- The open-source core is released and stable enough to be the obvious self-hosted alternative.
- Hosting, data handling and retention terms are published and reviewed.
- There is a clear export path: a hosted customer can take their scopes, knowledge, evidence and reports out at any time.
- The project can sustain itself without weakening the open core - no capability will be moved behind the paid service to create demand.

This phase is a direction, not a promise of a date or a product. If it cannot be done without compromising the open core or the honesty rules, it will not be done.

## Cross-phase commitments

These hold in every phase, and a phase does not ship if it breaks one:

- **Honesty.** No zero-false-positive claims, no invented dates, no capability claim without something testable behind it. Status words keep their meaning.
- **No evasion.** WAF, CAPTCHA and bot-control bypass stays a `never` rule in every release.
- **Scope is enforced.** No phase adds a tool that reaches a target outside the chokepoint.
- **Secrets stay sealed.** No phase adds a path for vault content into prompts, reports, logs or the dashboard.
- **Read-only by default.** State-changing testing stays behind flags and approval on accounts Hackbot created; destructive tests are never allowed.
- **Local-first.** No phase makes a Hackbot-operated service required to use the core.
- **Offline tests.** Every phase adds offline tests for its behavioural claims.
- **Docs move with code.** Behaviour changes update the relevant document in the same change.

## Non-goals

Not on the roadmap, in any phase:

- Mass exploitation, credential stuffing, password spraying or automated account takeover at scale.
- WAF, CAPTCHA, bot-control or rate-limit evasion.
- Brute force, denial of service, or network exploitation beyond scope-bound, read-only verification.
- An exploit marketplace or a library of weaponised payloads.
- A closed-source-only release of the core.
- "Fully autonomous" operation that skips authorization, ownership or human judgement where it is needed.
- Zero-false-positive marketing.

## How progress is reported

- This page changes when a phase changes status - not before.
- When the source is public, every "built" claim names the code path and the test behind it; the README status table and this roadmap are updated in the same change.
- Changes to the roadmap's scope are noted at the top of this file with what changed and why. Dates may be added to this page only when they are commitments we control; none are planned.
