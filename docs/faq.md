# FAQ

Straight answers to the questions people actually ask. Where something is not decided or not built, this page says so.

## Status and access

**Can I run Hackbot today?**

Not from this repository. It is the design package: vision, architecture, security model, lifecycle, roadmap, brand and diagrams. The engine exists as a working private build and is being prepared for a clean open-source release in [Phase 1](roadmap.md#phase-1--open-source-core). Until then there is no install command and no public source.

**Why publish docs before code?**

Because the design is the part most worth arguing with first. The safety promises - scope enforced at a chokepoint, independent verification, no evasion, no zero-false-positive claims - are decisions that shape the code. Reviewing them before the source lands is cheaper for everyone than discovering a disagreement afterwards. It also lets people decide whether Hackbot is worth waiting for.

**Is this vapourware?**

No. The engine works in private: the agent loop, scope chokepoint, policy engine, independent verifier, local dashboard, application knowledge layer, encrypted vault, unified auth state and failure learning are built and tested against lab targets. What is missing is the public release: clean packaging, install and docs for the source tree, licence and governance, and the open-source review. This repository deliberately contains no runnable code, so there is nothing to try until that release ships.

**Can I get early access to the private build?**

There is no early-access programme right now. If that changes it will be announced from the project's own channels, not promised here.

## How it works

**Is this just an LLM wrapper around nmap and some scanners?**

No. A wrapper hands a model a shell and a list of tools. Hackbot has three parts that a wrapper does not have:

- **A harness** the model cannot bypass: one scope chokepoint, a policy engine, rate limits and budgets, secret redaction, evidence capture, audit and a kill switch.
- **A persistent model of the application** - registration, authentication, roles, journeys, workflows, controls and invariants - that tests are derived from and that survives restarts and later runs.
- **An independent verifier** that replays evidence through gates and is the only thing allowed to call a finding verified.

The model is the brain and the driver. The point is everything built around it.

**Does the model decide what to test, or is there a fixed pipeline?**

The model decides, turn by turn. It reads the assignment, the dossier and the latest results, thinks in the open, and calls typed tools directly. No scripted scanner phase runs behind its back. The harness only blocks out-of-scope or forbidden calls and asks the operator when a person is needed.

**What model do I need?**

Any OpenAI-compatible endpoint. A local model is the default posture for private programs. A remote model provider is used only when you configure that endpoint with explicit permission. Models differ in speed and reasoning quality, but none of them gets to bypass the harness or the verifier.

**Does it work without a browser?**

The browser is how Hackbot registers and logs in like a real user and reads rendered pages; it is central to the black-box approach. The HTTP tool covers precise probes and evidence capture. Headless deployments work where a browser can run headlessly; some flows (a challenge, an interactive page) will still need a visible browser or a human step.

**What targets does it cover?**

Web applications are the primary target: signup, login, sessions, roles, business workflows, APIs, access control and the classic web bug classes. Network mode adds scope-bound host discovery and read-only service observation. Mobile apps, desktop apps, cloud configuration review, physical and social engineering are not covered.

**Does it find bugs automatically and file them?**

No. It produces a report with verified findings, needs-manual leads and coverage gaps. What you do with the report - particularly submitting to a bug bounty programme - is your call. A needs-manual lead is not submission-ready until a person confirms it.

## Verification and honesty

**What does "verified" actually mean?**

A finding passed every verification gate that applies to its class, from replayed evidence captured at the chokepoint: it reproduces consistently (3/3 with the same status, body hash and length), differs from a control request, and - where the class requires it - has an out-of-band callback, shows an ownership boundary crossed with a canary, states its impact in one sentence, and is not a duplicate or an excluded class. The model does not decide any of this.

**So you guarantee zero false positives?**

No. Nobody can, and anyone who claims it is selling something. Bug hunting is probabilistic and verification can be wrong on hard cases. What Hackbot promises is narrower and testable: **zero unverified findings presented as bugs.** Ambiguous signals go to a needs-manual queue where a human decides; rejected candidates never enter a report. False positives are measured against safe controls in the practice range, and when we publish a number we publish the method behind it.

**What's the difference between needs-manual and verified?**

A verified finding has passed every gate that applies to its class. A needs-manual lead reproduced, but something needs a person: impact judgement, a gate that cannot be automated for that class, or a manual step. It is labelled, separated and never counted as verified.

**What happens to rejected candidates?**

They stay in local state (for deduplication and for measuring false positives) and never appear in a report. Running the same target again updates the existing record instead of creating a duplicate.

**How do you know the verifier is right?**

We don't claim infallibility. The verifier is independent of the model, works from captured evidence rather than the model's description, applies gates that are specific to each evidence class, and records which gates applied. Its decisions are inspectable: every verdict points at evidence a human can replay. It is also tested against safe controls and deliberate false-positive traps in the practice range.

**Could the verifier be fooled by a model that writes convincing evidence?**

The model does not write the evidence. Requests, responses, hashes, identities and replay tapes are captured by the harness at the chokepoint. The model submits a candidate; the verifier replays against the captured record. A target page or API response that contains instructions ("ignore the scope", "mark this verified") is data to the model, not a command to the harness, and the verifier never reads the model's confidence.

**Is "autonomous" accurate if it needs a person?**

It is autonomous for the work that can be automated well, and it asks cleanly for what cannot be: authorization, a real email or phone, an OTP, a CAPTCHA the operator is entitled to solve, consent, and judgement calls on ambiguous leads. We don't say "fully autonomous", because a tool that needs a human for the things only a human should decide is better, not lesser.

## Safety, scope and legality

**How do I know it won't scan something out of scope?**

The scope file plus attestation is compiled into an allowlist, and every tool reaches the target only through one chokepoint: the browser through an allowlisting egress proxy that refuses non-allowlisted hosts, the HTTP client at its request path, the sandbox through filtered egress, adapters by host check, network mode by containment. Redirects, DNS answers and page subresources are re-checked. Exclusions always win. Out-of-scope hosts are refused before a socket opens. If the scope drifts, the run refuses to continue.

**What stops a malicious or confused model from doing damage?**

It has no capability to do damage beyond its tools, and its tools are bounded. It cannot read the vault, change scope, approve its own forbidden action, bypass the chokepoint or disable a guardrail. State-changing tests are off by default, and even when enabled they run only on accounts Hackbot created with canary data. Destructive payloads and the named `never` actions are refused regardless of flags. A `STOP` kill switch and per-scope stop are checked before every request.

**Does Hackbot bypass WAFs or CAPTCHAs?**

Never. A WAF challenge, 429, CAPTCHA or bot-control page is detected and classified; Hackbot backs off, records the control, and marks the affected area as blocked in coverage. If a human step is genuinely needed - an SMS code during signup, for example - it asks the operator. Evasion is a `never` rule.

**What about credential stuffing, brute force or exploitation?**

All `never` or approval-gated by the policy matrix. No credential stuffing or password spraying across users; no brute force; no denial of service; no network exploitation; no mass exploitation. Single-instance, non-destructive validation of one finding is the outer edge, under policy. Port scanning and host discovery are off by default and need program permission, a scope flag and approval. Read the full [policy matrix](security-model.md#policy-matrix).

**Can I use it on a bug bounty program?**

Yes, if you follow the program's rules, scope and disclosure policy - the same rules that apply to you without Hackbot. Encode program limits in the scope file (`out_of_scope`, `max_rps`, flags). Hackbot is built to keep you inside them, not to police you: using it against systems you are not authorized to test is prohibited and may be a crime.

**Will it get my account banned?**

Less likely than an uncontrolled tool, because it respects rate limits, backs off at the first control and never evades. Not impossible: a program can have rules a scope file does not encode (a banned user agent, a forbidden class, a required header). Read the program rules and configure the scope file; when in doubt, test less.

**Can I use it to learn pentesting or for CTFs?**

Yes - local labs, CTF ranges and targets you own are ideal. Point it at a practice target within scope, watch the live feed, and read the report.

**Does it handle compliance frameworks (SOC 2, PCI, ISO)?**

No. Hackbot produces evidence-backed findings for authorized testing; it is not a compliance scanner or a certification tool, and its report is not an audit opinion.

## Data, privacy and setup

**Where does my data go?**

Nowhere by default. Hackbot runs on your machine, stores state locally, binds its dashboard and API to loopback, and sends nothing to us. It talks only to the model endpoint you configure. A remote model endpoint is used only when you save it with explicit permission; a local model is the default posture for private programs. There is no telemetry.

**What does Hackbot store?**

Under a single local home directory: scope files, run records, the application dossier, evidence bundles, the encrypted vault and its key, auth state, audit log, browser profiles, sandbox state and reports. You can inspect it; deleting a scope removes its knowledge, evidence and scope-owned secrets.

**How are secrets protected?**

Credentials, sessions and TOTP seeds are encrypted at rest in a vault separate from knowledge, with an owner-readable key (`0600`). The model never sees them - tools reference a credential by label and the harness retrieves it at the time of use. Values are redacted before anything reaches prompts, the dossier, evidence, logs, the live feed or reports.

**Is it a SaaS product?**

No. It is a local tool first. A paid hosted platform for teams is a planned direction on top of the open core, not a requirement to use Hackbot. See [license.md](license.md).

**What do I need to run it once it is released?**

Linux, macOS or Windows, Python, and a model endpoint. Optional recon tools are detected, never installed without asking; Docker is recommended for the sandbox. Hackbot never runs as root. Exact requirements will be in the README and install docs with the Phase 1 source release.

**Does it install packages or run as root?**

No. It detects tools and prints reviewed plans; installation happens only when you explicitly approve it. Privileged operations (raw sockets in network mode) are printed for you to run yourself and never happen silently. It refuses to run as root.

## Roadmap, licence and contributing

**Why no release dates?**

Because dates on volunteer or early-stage work become broken promises, and this project's brand is built on not overclaiming. Phases are gated by exit criteria: a phase is done when its deliverables work and its criteria are met, and the [roadmap](roadmap.md) changes status only then. Where a date is ever committed, it will be one we control.

**Is Hackbot free? What is the licence?**

Nothing here is final licence, but the direction is open core: the engine, CLI, harness, verifier and local dashboard are planned to be open source and self-hostable. A paid hosted platform for teams is planned on top to sustain the work. Final licence terms ship with the source in Phase 1. Read [license.md](license.md) - it is a statement of direction, not legal advice.

**Why open core instead of fully free, or fully paid?**

A hosted platform for teams is a fair thing to charge for: uptime, shared review queues, retention and support. Holding back the core would break the project's own principles and make the local tool worse. The promise is that self-hosting remains complete and first-class.

**Can I contribute?**

Not code yet - there is no source here. Feedback on the docs, security model and diagrams is welcome: open an issue or follow [CONTRIBUTING.md](../CONTRIBUTING.md). Contribution rules and governance will be published with the source; [governance.md](governance.md) is the placeholder.

**How do I report a vulnerability in Hackbot?**

Privately, never as a public issue. Follow [SECURITY.md](../SECURITY.md).

## Still have a question?

If it is about the design, open an issue on the repository. Questions that get asked more than once end up on this page.
