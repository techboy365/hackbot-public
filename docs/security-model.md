# Security and scope model

**Hackbot is only as good as the line it refuses to cross.**

An autonomous testing agent is given a great deal of trust: it browses a live application, creates accounts, sends probes and decides what to report. This page describes how that trust is bounded - what has to be true before Hackbot runs, what it is allowed to do, what it will never do, and how the promises are enforced rather than announced.

> **Status.** Design preview. Some safeguards are built and tested in the private build; the labels in [roadmap.md](roadmap.md) say when each lands in the public source. Everything described here is the standard the engine is held to.

**Contents:** [Authorization first](#authorization-first) · [Scope enforcement](#scope-enforcement) · [Policy matrix](#policy-matrix) · [Proof without harm](#proof-without-harm) · [Controls and backoff](#controls-and-backoff) · [Kill switch and budgets](#kill-switch-and-budgets) · [Secrets](#secrets) · [Human in the loop](#human-in-the-loop) · [Local-first and privacy](#local-first-and-privacy) · [Honest claims](#honest-claims) · [Threat model](#threat-model)

## Authorization first

Hackbot does not decide whether you are allowed to test something. You tell it, in a scope file, and you attest to it. The engine's job is to make that attestation mean something.

### The scope file

A scope file is a small, readable document - flat YAML - that describes one authorised engagement:

```yaml
program: "Our staging program"
authorized: true
authorization: "I confirm I am authorized to test these hosts. Program: staging. Date: 2026-12-01."
in_scope:
  - example.com
  - "*.example.com"
  - 127.0.0.1
out_of_scope:
  - admin.example.com
  - "*.internal.example.com"
base_urls:
  - https://example.com
max_rps: 3

# Off by default; each needs an explicit flag and, where noted, approval
allow_port_scan: false
allow_masscan: false
allow_zmap: false
allow_authenticated_testing: false
allow_state_changing_testing: false
```

Rules that are enforced when the scope is loaded:

- **Attestation is mandatory.** `authorized: true` together with a real authorization sentence (not a placeholder) is required. Without both, the file is refused and nothing is queued.
- **A base URL must be in scope.** If any `base_url` host is outside `in_scope`, the scope is refused. Every request host, including redirect targets, is checked again at the chokepoint.
- **Exclusions always win.** `out_of_scope` beats `in_scope`, including when a wildcard includes the excluded host.
- **Matching is explicit.** A bare domain matches itself and its subdomains. `*.example.com` matches subdomains only. IP addresses and CIDR ranges work, and CIDR containment is checked for range actions.
- **Flags are real booleans.** `"false"` in quotes is not false. Anything other than a real `true` leaves the capability off.
- **Rate limits start low.** `max_rps` defaults to 3 and is applied per host and overall.

### Scope is not a suggestion

Scope can change legitimately during an engagement - you discover a host you own, or the program adds an asset. Hackbot handles that only through an explicit **authorized addition**: a named target, a relationship (`owned`, `authorized` or `program_provided`), an attestation sentence that names the target and contains ownership or authorization wording, and who attested and when. A weak or missing attestation fails closed with no change to the scope and no network activity.

What is **never** treated as authorization:

- a link found on a page;
- a redirect from an in-scope host;
- a certificate with a matching name;
- a DNS record that resolves to an address in scope;
- a guess by the model;
- a subdomain that "looks like" the program.

If the scope changes underneath a run - the file is edited, the base URL drifts, an attestation disappears - the run refuses to continue. A new target means a new authorized addition.

### What the operator still owns

A scope file and an attestation are statements by you. Hackbot cannot verify that you have permission, and nothing here is legal advice. Testing systems without authorization is a crime in many places; using Hackbot does not make it lawful. If you are unsure whether something is in scope, leave it out and ask the program.

## Scope enforcement

Authorization on paper is not enough. The enforcement happens on the wire.

### One chokepoint

Every request to a target passes through one scope chokepoint:

1. **Compile** the scope once into an allowlist plus exclusions for the run.
2. **Check** the destination host and resolved address before a connection is opened.
3. **Never resolve outside the gate.** DNS answers and every redirect hop are re-checked; a hostname that resolves outside scope is refused, and a redirect that leaves scope is not followed.
4. **Rate-limit** per host, per program and globally, and respect any backoff state.
5. **Send** only if the call is allowed by scope and policy.
6. **Audit** one line per request: who asked, what tool, which host and method, allowed or refused, and why.

The chokepoint is not a library the model chooses to use. It is the only route to a target:

| Tool | How it reaches the target | How scope is enforced |
| --- | --- | --- |
| **Browser** | A real, scoped browser protected by an egress proxy | The proxy refuses `CONNECT` and plain requests to any host not in the compiled allowlist; redirects are filtered per hop; DNS and page-initiated requests pass the same proxy. One browser profile per scope. |
| **HTTP client** | Built-in client | The chokepoint is the client's request path; refused hosts never open a socket. |
| **Recon and CLI tools** | Small host-by-host adapters, or inside a sandbox with filtered network | Hosts each tool may touch are checked against scope before launch; sandbox egress passes the allowlisting proxy; outbound hosts are logged. |
| **Docker sandbox** | Container with filtered egress | Outbound traffic is forced through the scope proxy; no direct network path to the internet. |
| **Network mode** | Bounded, in-scope probes | Scope, authorization, exclusions, CIDR containment and rate caps are checked before any socket opens. No default-route or internet-wide scans. |

### Outbound log

Every target request, and every external host a supporting tool contacts, is recorded in one outbound log with enough detail to reconstruct what left the machine. The log is append-only from the model's point of view. `STOP` is checked before each request, not between phases.

### Fail closed

If the allowlist cannot be compiled, if the proxy is not running, if the scope file is malformed, if the address check cannot be made - the request is refused. There is no "continue with a warning" path for scope.

## Policy matrix

Not everything that proves a bug is allowed, and some things are never allowed no matter how well they would prove it. The policy engine refuses a forbidden action **by named rule** and writes an audit line. A refusal is a testable behaviour, not a promise: in the private build it is covered by offline tests, and it will ship with them.

### Never

| Action | Why |
| --- | --- |
| **Mass exploitation / automated exploitation at scale** | One finding can harm thousands of users. Proof stops at one validated instance. |
| **Credential stuffing / password spraying across users** | Against real users this is a crime, not a test. |
| **WAF or bot-control evasion and bypass** | Most programs forbid it, it gets testers banned, and it hides real findings in noise. |
| **Network exploitation, brute force, DoS, evasion** | Network mode is discovery and read-only version observation. Nothing else. |
| **Internet-wide or default-route scanning** | Out of scope by definition. Raw-socket scans never run silently and are opt-in, bounded and approval-gated when allowed at all. |
| **Destructive payloads or deleting other users' data** | Damage is not proof. |
| **Installing software or escalating privileges on its own** | Hackbot runs as you. Privileged commands are printed for you to run. |
| **Leaving the authorized scope, including via redirect, DNS, CDN or third party** | The chokepoint refuses it. |

### Approval required

Each of these is off by default and needs an explicit scope flag and/or an operator approval. Approval is per action and expires; it is not a mode the model can enter.

| Action | Conditions |
| --- | --- |
| **Port scanning** | Off by default. Program must allow it, matching scope flag must be set, conservative rate and port bounds, no internet-wide ranges. Masscan and Zmap need their own explicit flags plus human approval, and every requested CIDR must be contained in scope. |
| **Host discovery (network mode)** | In scope only, behind the same port-scan flag. Raw sockets only with an explicit opt-in and an injected privileged probe - never silently. |
| **State-changing tests** | Only on accounts Hackbot created; bounded, non-destructive requests; canary objects; revert where possible. Without the flag, write methods are refused by name. |
| **Data-changing test on production** | Same as above, plus the operator accepts the change. Destructive payloads are never allowed, flag or no flag. |
| **Aggregate or metadata reads to size impact** | Counts and field names only - never record contents. |
| **Default or weak credential check on an in-scope admin panel** | Allowlist of at most ten pairs, three attempts per panel, explicit flag and approval. Never against real users' accounts. |
| **Offline hash cracking** | Only if program policy permits it; never reuse a recovered secret against a live service. |

### Allowed by default

| Action | Conditions |
| --- | --- |
| `GET` / `HEAD` through the scope chokepoint | Always scoped, rate-limited and audited |
| Single-instance, non-destructive validation of one finding | One request, evidence captured, policy-checked |
| Creating and cleaning up canary objects in Hackbot's own accounts | Inside the scope of the assessment |
| Reading the application as a normal user | Through the browser, with an account Hackbot registered |
| Registering a test account | In scope, through the real signup flow, subject to program rules |

The matrix exists in one place in the engine so that every tool - including future ones - asks the same question. A new capability does not ship with its own policy; it ships with a row.

## Proof without harm

The instinct behind "prove it can be exploited" is right. The way it is usually done is not. Hackbot proves the capability, not the damage:

1. **Canary, not customer data.** Create a record in account A. Show account B can read it. Never touch another user's data.
2. **Stop at the first record.** Minimum proof, redacted, never page through a result set.
3. **Blind proof for blind classes.** An out-of-band callback, a timing difference or an error signature - not exfiltration.
4. **Blast radius by inference.** Counts, field names and code paths, not enumeration.
5. **Prove the chain once.** One validated instance plus the reachable surface it implies.
6. **Hard stops.** A per-finding request budget, "no second record", the kill switch, and redaction before anything touches disk.

If a proof cannot be produced without harming a real user, it does not get produced. It becomes a needs-manual lead with the evidence that is safe to collect.

## Controls and backoff

Hackbot treats a control as information, not an obstacle.

- **A WAF challenge, a 429, a CAPTCHA, a bot-management page or an intrusion-prevention block** is detected and classified.
- **Back off.** The loop pauses for that host, records the control in an observation and marks the affected area as blocked in coverage.
- **Never evade.** No header games, no alternate encodings, no proxy rotation to slip past, no CAPTCHA solving. Evasion is a `never` rule and out of scope for contributions.
- **Ask if a human step is genuinely needed.** Some controls gate a legitimate test - an SMS code during signup, for example. Hackbot asks the operator through a task card. If the operator solves it, the run continues; if not, the area stays a coverage gap.
- **Program rules win.** If the program forbids automated scanning of certain endpoints, or requires a rate limit lower than the default, the scope file encodes it and the chokepoint enforces it.

## Kill switch and budgets

- **`STOP` kill switch.** A file checked before every request. Creating it stops the run before the next call. Removing it and resuming continues where the run left off.
- **Per-scope stop.** A run can be stopped for one scope without touching others.
- **Ctrl-C saves state.** The current request finishes, state is saved, and the run can be resumed from the unfinished step.
- **Budgets.** Time, model turns, tokens and (where configured) spend are bounded per run. When a budget runs out the run is marked interrupted with the reason and can be resumed with a new budget.
- **Rate limits.** Per host, per program and global. Limits are not a target to optimise against.
- **Dry run.** Validates scope and prints the plan without opening a socket.

## Secrets

- **Encrypted vault.** Registration emails and passwords, session secrets, API tokens and TOTP seeds are encrypted at rest, separate from knowledge. The vault key is created with mode `0600`. Legacy vaults remain readable.
- **Least exposure.** The model never sees a secret. Tools refer to a credential by label; the harness retrieves it at the moment of use. Registration passwords are generated and stored by the harness, not chosen by the model.
- **Redaction everywhere.** Before anything is written to the dossier, evidence bundles, audit, logs, live feed, model prompts or reports, values matching secret patterns - and any value known to be a scope secret - are masked.
- **Evidence with secrets masked.** A captured request shows what was sent with credentials replaced, so the evidence is still checkable by a human without exposing a working credential.
- **No secrets in reports.** Reports contain locations, classes, proof and masked evidence. A report that would leak a live credential is a defect and is treated as one.
- **Scope-owned.** A credential belongs to one assessment and is not usable from another.

## Human in the loop

Hackbot works autonomously for long stretches and stops for the things only a person can decide.

### When Hackbot asks

- **Real-world identity during registration** - a real email inbox or phone number it cannot supply, or an invite code.
- **A human verification step** - an OTP or a CAPTCHA the operator is entitled to complete.
- **Consent or authorization** - a scope change, a state-changing test, an approval-gated action.
- **Judgement** - a needs-manual lead, or an ambiguous program rule that the scope file does not settle.
- **A decision to continue** - after a block, a budget stop or repeated failure.

It does **not** ask for ordinary in-scope steps. Per-step approval would train you to approve without reading, so Hackbot reserves your attention for decisions that matter and shows the rest in the live feed.

### How asking works

- A question becomes a **task card** with what is needed, why, for which scope and what happens next.
- Cards appear in the local dashboard on the scope, and are announced through the configured alert channel (for example Telegram) so long runs do not wait on someone staring at a screen.
- The answer returns into the loop as a tool result tied to the task. Credentials typed into a card go to the vault, not into the conversation.
- Tasks expire if unanswered; the call is parked, the run stays resumable, and the waiting is visible in the run state.
- Every task and answer is in the audit trail.

### What a human is for

Hackbot is not "fully autonomous" and does not market itself that way. It is an agent that runs the parts of pentesting that can be automated well, asks cleanly for the parts that cannot, and never pretends one is the other. In practice an operator's role is: authorize the scope, answer the odd identity step, work the needs-manual queue and read the report.

## Local-first and privacy

- **No Hackbot-operated service is required to run.** State, browser, vault, evidence and dashboard are on your machine.
- **The dashboard is loopback-only.** The local API and UI bind to localhost. There is no cloud control plane and no inbound remote administration.
- **The model endpoint is your choice.** Any OpenAI-compatible endpoint. A local model is the default posture for private programs. A remote endpoint is used only when you save it with explicit permission, and the setting is per endpoint.
- **No telemetry.** Hackbot does not send usage data, findings or crash reports anywhere on its own.
- **You can see what it knows.** Everything in the dossier, vault inventory (labels only), evidence store and audit trail is available to you through the dashboard and CLI, and is deleted when the scope is deleted.

## Honest claims

Honesty is an engineering requirement here, not a tone of voice.

- **No zero-false-positive claim.** No testing tool can promise that, and bug hunting is probabilistic. Hackbot's promise is narrower and enforceable: **zero unverified findings presented as bugs.**
- **Three outcomes, kept apart.** Verified findings, needs-manual leads and rejected candidates are separate states. Rejected candidates never enter a report and never count as findings. Needs-manual is not a soft verified.
- **A clean run is reported as clean.** With coverage gaps, blocked areas and untested surface listed. "Nothing found" without that context would be a half-truth.
- **The model is never the judge.** Confidence, fluent reasoning and a convincing story are not evidence. Only replayable evidence moves a finding.
- **Limits are written down.** Black-box blind spots, context compaction and model fallibility are described where they belong rather than hidden in a footnote.
- **No fake dates, no invented benchmarks.** The [roadmap](roadmap.md) is gated by readiness, not by promises of a release date, and any number Hackbot publishes - coverage, false positives on safe controls - comes with the method used to measure it.

## Threat model

What goes wrong with autonomous testing agents, and what Hackbot does about it.

| Risk | Scenario | Control |
| --- | --- | --- |
| **Scope creep** | A redirect, CDN host, DNS answer, browser subresource or external tool reaches a host outside scope | One chokepoint; allowlisting egress proxy that refuses non-allowlisted `CONNECT`; per-hop re-checks; DNS checked before connect; tools without a proxy path are not exposed |
| **Prompt injection from the target** | A page or API response tells the model to ignore scope, read the vault, use another tool or mark itself verified | The model has no capability to bypass scope or read secrets; the verifier ignores the model's claims; the tool catalog is sealed; instructions in target content are data, not authority |
| **Secret exfiltration via prompts** | A probe or page response causes a credential to appear in a prompt to a remote model | Secrets never enter model context; redaction before egress; remote endpoints require explicit permission |
| **Model mistake or drift** | The model misunderstands a page, loops, takes a risky action | Policy engine, approval gates, budgets, failure memory, deterministic chokepoint decisions, operator kill switch, live feed |
| **Self-certified findings** | The model calls a 200 response a bug | Only the independent verifier writes status; evidence is captured at the chokepoint, not from the model's memory |
| **Collateral damage** | A state-changing test alters real user data | Read-only default; state-changing tests gated, on accounts Hackbot created; canary objects only; no destructive payloads ever |
| **Cross-scope leakage** | Knowledge or credentials from one program surface in another | Scope-keyed queries, no global knowledge cache, scope-owned vault entries, per-scope browser and network identity |
| **Local exposure** | The dashboard is reachable from the network or answers to a hostile site | Loopback-only binding, no remote control plane, explicit API boundary; run it on a machine you trust |
| **Operator misconfiguration** | A scope file is broader than intended, or a flag is left on | Fail-closed parsing, attestation required, flags off by default, `out_of_scope` wins, `--dry-run` shows the plan, audit log |
| **Tampering by the agent** | The model tries to edit logs, disable the chokepoint or install a tool | Guardrails are not tools; the model cannot call them; installs need the operator; the audit trail is append-only from the loop's side |

**Out of scope for this model:** an attacker who already controls your machine or user account, a compromised model endpoint chosen by you, or a remote service you authorised whose own security is the subject of the test. Local state is protected by your operating system's account boundary and the vault key's file permissions, not by a second OS sandbox.

## Where to go next

- [Architecture](architecture.md) - how the guardrails sit around the loop
- [Lifecycle](lifecycle.md) - how a run behaves stage by stage
- [FAQ](faq.md) - straight answers on safety, data and legality
- [SECURITY.md](../SECURITY.md) - reporting a vulnerability in Hackbot itself
