# Architecture

**One agent loop. Guardrails everywhere else. An independent verifier owns every verdict.**

Hackbot is built from a small number of ideas with sharp boundaries between them. This page describes the parts, what each one may and may not do, and where state lives.

> **Status.** Design preview. The engine exists as a working private build and is being hardened for release; this page describes its architecture. What ships publicly in each phase is in [roadmap.md](roadmap.md). Status words (built / next / planned) are used only where the distinction matters.

**Contents:** [At a glance](#architecture-at-a-glance) · [The agent loop](#the-agent-loop) · [Harness guardrails](#harness-guardrails) · [Tools](#tools) · [Application knowledge](#application-knowledge) · [Memory, auth and secrets](#memory-auth-and-secrets) · [Independent verification](#independent-verification) · [Reporting](#reporting) · [Operator surfaces](#operator-surfaces) · [Storage and isolation](#storage-and-isolation) · [Runtime and deployment](#runtime-and-deployment) · [Limits and failure modes](#limits-and-failure-modes)

## Architecture at a glance

<p align="center">
  <a href="assets/architecture.html"><img src="assets/architecture.png" alt="Hackbot architecture: operator surfaces feed one agent loop where the LLM brain drives typed tools through harness guardrails; application knowledge, an encrypted vault, unified auth state and failure learning persist per scope; an independent six-gate verifier decides what counts as a finding." width="100%"></a>
</p>

<p align="center"><sub>Static diagram: <a href="assets/architecture.png">architecture.png</a> (<a href="assets/architecture.svg">SVG</a>) · Zoomable, with notes: <a href="assets/architecture.html">architecture.html</a></sub></p>

Read the diagram from top to bottom:

1. **Operator surfaces** - the local dashboard, the command line, alerts and human-task cards watch, steer and answer the loop.
2. **The agent loop** - the LLM brain reads, decides and calls typed tools; the harness guardrails allow, refuse or park each call.
3. **The pillars** - application knowledge, the encrypted vault, unified auth state, persistent memory and failure learning accumulate per scope.
4. **The verifier** - an independent gate replays evidence through six checks and is the only thing that can call a finding verified.
5. **Tools and the target** - every tool crosses the scope chokepoint on its way to the authorized target.

## The agent loop

Hackbot is not a pipeline of hard-coded phases. It is one continuous loop that behaves like a careful tester working a target, and it is driven by the model.

### One brain, driving directly

The model receives a bounded view of the world:

- **the assignment** - authorised targets, program rules and exclusions, objectives, notes, account labels and auth state;
- **the application dossier** - what is known about the app, with confidence and provenance;
- **the latest results** - tool output, open questions, failed attempts and their classifications;
- **the methodology digest** - Hackbot's own playbooks and bug-class notes;
- **the sealed tool catalog** - every tool it is allowed to call, with typed arguments and when each applies.

It never receives secrets, vault contents or raw credentials. Those are referenced by label, and used by the harness on the model's behalf.

In each turn the model:

1. **thinks** about what it knows and what is uncertain - this reasoning is streamed to the live feed;
2. **decides** the next action as one hypothesis, one safe action and one falsifier: *what I expect, what I will do, what result would prove me wrong*;
3. **calls** a typed tool directly, with structured arguments;
4. **reads** the result as the next message in the conversation and continues.

There is no hidden planner choosing its agenda, no fixed sequence of scanner phases running behind it, and no per-step approval ceremony for ordinary in-scope work. The model is the driver.

When a job gets large, the driver can delegate a narrow, read-only subtask (for example, "summarise every form on these ten pages") to a specialist context. Delegated contexts share the same scope, chokepoint and evidence rules, and return findings to the driver; they are a convenience for a bigger working memory, not a second brain with its own agenda.

### Pre-flight and lifecycle of a run

- **Pre-flight.** A run does not start until the configured model answers a real completion. If pre-flight fails, the run is refused and the refusal is recorded - Hackbot never starts silent reconnaissance while the model is unreachable.
- **Scope and auth load.** The attested scope is loaded, policy is compiled for it, and operator task cards are prepared.
- **The loop.** The model works through register → authenticate → understand → test, with verification running whenever a candidate is submitted and learning happening throughout. See [lifecycle.md](lifecycle.md).
- **Compaction and checkpoints.** Conversation history is summarised when it grows too large, and progress is checkpointed so the run can stop and resume. Knowledge, evidence and failure memory live in the dossier, not in the context window, so nothing important depends on the model remembering it.
- **Pause and resume.** `STOP`, a rate-limit backoff, a human-task wait, a budget checkpoint, Ctrl-C or a machine restart all leave the scope resumable. Resuming continues from the record, not from scratch.

### What the model is not allowed to do

The model cannot set a verdict, read a secret, extend the scope, approve its own forbidden action, disable a guardrail or install software. Each of those is either absent from the tool catalog or enforced by the harness. The model can ask for things; the harness decides.

## Harness guardrails

The harness is the boundary around the loop. During normal work it is silent. It speaks when it refuses a call - with a plain reason the model can read - or when it needs a human.

| Guardrail | What it does | Where it refuses |
| --- | --- | --- |
| **Scope chokepoint** | Every browser request, built-in HTTP call, external CLI host and network probe is checked against the compiled scope. | Before a socket opens. Out-of-scope host, excluded host, redirect target outside scope, DNS answer outside scope, ambiguous wildcard. |
| **Policy engine** | Classifies every action as allowed, approval-gated or `never`, by named rule. | Any `never` action; any approval-gated action without the flag and approval; destructive payloads regardless of flags. |
| **Rate limits and budgets** | Per-host, per-program and global limits; token buckets; time, turn and spend budgets; backoff state. | When a limit or budget is reached. The call is parked, delayed or refused - never retried harder. |
| **Secret redaction** | Masks credentials, session tokens, keys and personal data before anything is written to knowledge, evidence, logs, prompts or reports. | On the way in and on the way out. A secret never reaches the model. |
| **Evidence capture** | Records requests, responses, hashes, timestamps, identity used and, where needed, a replay tape - at the chokepoint, not from the model's description. | Captures everything by default; nothing is taken on trust from the model. |
| **Audit trail** | Append-only record of what was asked, allowed, blocked, answered and reviewed. | Always on. Cannot be edited by the model. |
| **Kill switch** | A `STOP` file and a per-scope stop, both checked before every request. | Stops before the next request; removing the stop resumes where the run left off. |
| **Human tasks** | Turns a request for a real email, phone, OTP, CAPTCHA, consent or a judgement call into a task card on the dashboard and alert channel; the answer returns into the loop. | Parks the call until a human answers, declines or the task expires. |

**How a refusal looks.** A blocked call returns a structured, specific reason to the model - which rule fired, which host was outside scope, which flag was missing, which budget ran out. The model is expected to adapt: pick a different in-scope action, ask a human, or record what it learned. Refusals are not vague errors, and they are never retried behind the model's back.

**Why "silent unless it blocks or asks".** A harness that interrupts every step trains the operator to click "approve" without reading. Hackbot puts ordinary in-scope work through directly, and reserves operator attention for the decisions that genuinely need it: scope changes, approval-gated actions, real-world identity steps and manual verification. See [security-model.md § Human in the loop](security-model.md#human-in-the-loop).

## Tools

Every capability the model has is a typed tool in a sealed catalog. A tool the scope does not allow - or that is not installed and enabled - is either absent from the catalog or refused when called.

| Family | What it covers | Default posture |
| --- | --- | --- |
| **Browser** | A real browser for registering, logging in, reading rendered pages, filling forms and confirming that an account actually works. One browser profile per scope. | On |
| **HTTP** | Built-in HTTP requests for precise, repeatable probes and evidence capture. Read methods only unless state-changing testing is explicitly enabled. | On; `GET`/`HEAD` only by default |
| **Recon and CLI** | Subdomain, DNS, TLS, URL, JavaScript and optional template tools, plus optional bounded port-scan tools where the scope allows them. Missing optional tools are skipped, with a built-in fallback where one exists. | Recon on; port scanning off by default, flag and approval gated |
| **Docker sandbox** | Runs commands and untrusted tooling in an isolated container with restricted network egress through the same chokepoint. | On where Docker is available |
| **Offline analysis** | Local analysis of files already collected in scope - decoding, parsing, diffing, offline hashing where policy allows it. | On |
| **Knowledge** | Structured reads and writes against the application dossier (`index`, `read`, `query`, and recording observations). | On |
| **Memory** | Per-scope working notes that survive compaction and restarts. | On |
| **Human** | Asks the operator for a real email or phone, an OTP, a CAPTCHA, consent or a judgement call. | On |
| **Auth** | Unified login, logout, session refresh and account state using vault credentials. | Only when the scope enables authenticated testing |
| **Network** | Host discovery and port scanning in scope. Discovery and read-only version observation only. | Off; approval and explicit flag required |

Tools do not call the internet directly. The browser goes through the scoped egress proxy, the HTTP client and adapters go through the chokepoint, the sandbox has its network filtered, and external tools are forced through the same gate. The [security model](security-model.md#scope-enforcement) describes how.

## Application knowledge

The dossier is what makes Hackbot different from an agent with a shell. It is a persistent, structured model of the application under assessment - written and read through the Knowledge tools, not kept in the conversation.

### What is in it

| Section | What it holds | Why it matters for testing |
| --- | --- | --- |
| `components` | Front end, APIs, identity providers, storage, third parties, observable infrastructure | Where attack surface and trust boundaries are |
| `journeys` | What a user can do end to end: signup, login, onboarding, core actions | Testable paths and the states each one requires |
| `registration` | The signup flow, validation rules, email and phone verification, invite codes, trial limits | Account creation is the first thing Hackbot must really understand |
| `authentication` | Login methods, sessions, tokens, MFA and recovery flows, logout | Session and credential abuse classes |
| `authorization` | Roles, permissions, ownership rules, tenancy, admin surfaces | Access-control and IDOR classes |
| `workflows` | Multi-step business processes: checkout, approvals, refunds, invites, exports | State-machine and race classes |
| `controls` | WAFs, CAPTCHAs, rate limits, CSRF protections, security headers, bot defences | What must be respected, and what belongs in coverage gaps |
| `observations` | Raw facts learned from tools and pages, linked to evidence | The ground truth later inferences rest on |
| `failures` | Attempts that did not work, deterministically classified | Anti-loop memory |
| `open_questions` | Unknowns and contradictions the dossier has not resolved | The model's next investigation list |
| `assessment_areas` | Areas covered, not covered, or blocked, with reasons | Honest coverage reporting |

### What every entry carries

An entry is not an opinion in a log. Each one carries:

- **a status** - observed, inferred, verified, stale or needs revalidation;
- **a confidence** - how strongly the evidence supports it;
- **provenance** - which tool, which page, which account produced it;
- **evidence references** - pointers to the captured requests and responses, never the secrets in them;
- **freshness** - when it was observed and whether it still holds.

Changes are recorded as an append-only event trail. Re-ingesting the same observation is idempotent, so the dossier does not inflate.

### How it is used

- **Before testing**, the model reads the dossier to plan what to investigate.
- **During testing**, every result can update an entry, answer an open question, add a new one or mark a fact stale.
- **After a failure**, the failure is written to `failures` and fed back into planning.
- **On the next run**, the dossier is the starting point. Facts that may have changed - a session, a feature flag, a page layout, a permission boundary - are flagged for revalidation rather than trusted forever.
- **In verification**, the verifier checks that a finding is consistent with the scope and the dossier: is this host in scope, is this account ours, is this class excluded by program rules, is this a duplicate of something already known?

### Isolation and no global cache

Knowledge belongs to one assessment of one scope. There is no global knowledge table, no cross-program cache and no "remembered from another target" shortcut. Queries are bounded by scope, and alpha knowledge is invisible to beta by construction.

This is both a privacy property and an honesty property: a fact learned on one program is never used to assert something about another. Deleting a scope deletes its knowledge.

## Memory, auth and secrets

Four stores sit beside the dossier. All are per-scope, none are available to the model as raw data.

### Encrypted vault

- Credentials, registration emails and passwords, session secrets, API tokens and TOTP seeds live in an encrypted vault, separate from knowledge.
- The vault is encrypted at rest; its key file is created owner-readable only (`0600`). Legacy vaults remain readable.
- The model, the dossier, the evidence bundles, the prompts, the reports, the live feed and the dashboard never contain the secrets. Tools refer to a credential by label; the harness retrieves it at the moment of use and redacts it from everything that leaves.
- The vault is the only place a generated account exists in usable form. It survives restarts and later runs, and it is scoped so that one assessment's credentials cannot be used in another.

### Unified per-account auth state

Accounts have a way of ending up in contradictory states: logged in in one place, expired in another, a token in the model's head, a cookie in a browser profile. Hackbot keeps **one authoritative auth state per account**:

- configured - the account exists and has credentials;
- session - whether a session is currently valid, and which one;
- role and privileges - what that account can actually do;
- scope - which assessment and targets it belongs to.

The state is reconciled from what auth tools and the dossier observe, mirrored into the dossier, and updated when a session expires, a role changes or an account is locked. Tests that need two accounts receive two clear identities, not two vague paragraphs of history.

### Persistent memory

Per-scope workspace notes carry intent, caveats and plans across context compaction, checkpoints, restarts and later runs. Memory is for working state; the dossier is for facts; neither is used as evidence on its own.

### Failure learning

An agent without failure memory wastes a run repeating itself. Hackbot classifies every failed attempt deterministically (for example: blocked by a control, needs a human step, wrong assumption, transport error, insufficient permission) and records it. The model is then told what was already tried, under which conditions, and why it failed, and the harness refuses to blindly repeat an unchanged failed action - in this run and in later ones. When conditions change (a new account, a new session, a changed state), the block can be lifted deliberately, with a reason recorded.

No WAF or CAPTCHA is ever classified as "try something else"; it is classified as a control and handled by backoff and human tasks.

## Independent verification

Verification is the part of Hackbot that makes a promise worth trusting. **A successful tool call is never a vulnerability.** Only the verifier writes a status, and it does so from replayed evidence, never from the model's description.

### One record, one status

Every candidate has exactly one status at a time:

| Status | Meaning | In the report? |
| --- | --- | --- |
| **candidate** | Raised from an observation; not yet re-checked. | No |
| **verified** | Passed every gate that applies to its class, from replayable evidence. | Yes - as a verified finding |
| **needs manual** | The signal reproduced, but something needs a person: impact judgement, a gate that cannot be automated for this class, or a manual step. | Yes - clearly labelled as needing manual confirmation |
| **rejected** | Did not reproduce, was noise, failed a gate or was a duplicate. | **Never** - kept in state for deduplication and learning only |

A finding never moves from `rejected` to `verified` without new evidence. Needs-manual is not a soft verified: it is a lead with the evidence attached, and the report says so.

### The six gates

Gates run in order. The first failure ends the candidate.

| # | Gate | Question it answers | How it is decided |
| --- | --- | --- | --- |
| 1 | **Reproducible** | Does the same request give the same result again? | Replay 3/3: same status, same body hash, same length - against the saved request and the account it was made with |
| 2 | **Differential** | Is the behaviour caused by the probe, not the baseline? | A control request without the payload behaves differently, measured the same way |
| 3 | **Out-of-band** | For blind classes, did the target actually call out? | A unique callback to an OOB listener proves execution or interaction without reading a response |
| 4 | **Ownership** | Is there a real access-control boundary crossed? | Account B receives a canary object created in account A - or is refused where it should have been allowed |
| 5 | **Impact** | Can the consequence be stated in one sentence? | What is read, changed or executed, for whom, at what scale - with canary evidence, never customer data |
| 6 | **Novelty** | Is this new and reportable? | Not a duplicate of our own record (stable fingerprint of target, class, host, path and parameter), not public, not excluded by program rules or the accepted-class list |

Each candidate carries an evidence class that determines which gates are required for it. A reflected XSS proof and an exposed-configuration leak do not satisfy the same checks: the verifier applies the gates that make sense for the class, records which ones were applied, and never treats a gate as passed because it was skipped.

The verifier implements the gates itself. It does not ask the model whether a gate passed, and it records why a gate was not applied so a reviewer can disagree.

### What the verifier sees

The verifier works from the evidence bundle, not the conversation:

- the requests actually sent and the responses actually received, captured at the chokepoint;
- their hashes and lengths, the account identity used, and the scope they belong to;
- the replay tape that lets the verifier repeat the probe independently of the model;
- the control requests and their results;
- the candidate's claimed class and one-sentence impact;
- the program rules and exclusions.

If the evidence is incomplete, the candidate is not verified. If it is ambiguous, the candidate goes to needs manual.

### From candidate to report

- **Verified** → appears in the report with its evidence, manual-recheck steps and fix.
- **Needs manual** → appears in a separate, clearly labelled section with the reason it needs a person and what to check.
- **Rejected** → never appears in the report. It remains in state so the same noise is not re-litigated and so false-positive rates can be measured.

### What verification does not promise

It does not promise zero false positives. Verification is a set of mechanisms - replay, controls, out-of-band proof, ownership canaries, stated impact and deduplication - and it can still be wrong in hard cases. What it promises is that **nothing unverified is presented as a bug**, and that the difficult cases are handed to a human labelled as difficult.

## Reporting

A Hackbot report is written for the person who has to act on it. Each finding answers six questions in plain language:

1. **What it is** - one sentence.
2. **Why it matters** - the risk in the program's terms.
3. **Where** - the exact URL, endpoint or asset, and the parameter or account involved.
4. **Evidence** - what Hackbot sent and what came back, with secrets masked, plus hashes and the replay reference.
5. **How to check by hand** - click-and-copy steps a triager can follow.
6. **How to fix it** - a concrete remediation, not "apply security best practice".

The machine-readable export carries the same findings and evidence references for pipelines and scripts.

The report also carries the honest context that a list of findings usually lacks:

- **What was tested** - scope, accounts, areas covered, tools used.
- **Coverage gaps** - what was not reached, what was blocked by a control, what ran out of budget, what is unproven.
- **New surface since the previous run** - built from the live asset graph of hosts, endpoints and technologies, so a second run shows what changed instead of repeating everything.
- **Needs-manual leads** - separated from verified findings.
- **Nothing else** - rejected candidates are never listed.

## Operator surfaces

| Surface | What it is for |
| --- | --- |
| **Local dashboard** | Live per-scope feed showing the model's reasoning, typed tool calls and what came back; dossier viewer; evidence viewer; review queue for needs-manual leads; human-task cards; report view. Light and dark theme. Binds to loopback only. |
| **Command line** | Scope management, run, resume, report, policy inspection and diagnostics. Scriptable and headless. |
| **Alerts** | Telegram notices when Hackbot needs you - a human task, a stopped run - or when a candidate clears verification. |
| **Human tasks** | Cards that ask for a real email, phone, OTP, CAPTCHA, consent or a decision, delivered in the dashboard and by alert. |

The live feed exists so that nobody has to take the agent on faith: you can watch what it is thinking, what it is about to call, what the harness said and what came back. It shows redacted content only. See [security-model.md § Human in the loop](security-model.md#human-in-the-loop) for how tasks work and expire.

## Storage and isolation

- **One home per installation.** State lives under a single Hackbot home directory on the user's machine: a local database for scopes, runs, knowledge, evidence, auth state and audit; the encrypted vault; browser profiles and sandbox state; reports. Nothing is sent to a Hackbot-operated service.
- **Per scope, isolated by construction.** Knowledge, memory, vault entries, auth state, evidence, browser profile, VPN profile and sandbox are keyed by scope. Queries cannot cross scopes. One scope has one browser, one network identity and one sandbox.
- **Deleting a scope** removes its knowledge, runs, evidence and scope-owned secrets, while keeping the home-level vault key. A scope-owned credential is not usable outside its scope.
- **Evidence integrity.** Evidence hashes are computed at capture. Replaying, exporting or compacting a conversation never reconstructs evidence from the model's memory. Every change to a finding is traceable to an evidence reference and a verifier run.

## Runtime and deployment

- **Runs as you.** Linux, macOS and Windows. Hackbot never runs as root and never installs packages unless you explicitly ask; privileged operations are printed for you to run yourself. Tool detection is check-only.
- **Optional toolchain.** Open-source recon and scan tools are optional. A missing tool is skipped, and built-in fallbacks cover the basics. Installation is always a reviewed plan followed by explicit approval.
- **Docker sandbox.** Commands and untrusted tooling run in a container where Docker is available, with network egress filtered through the scope chokepoint. It can be turned off explicitly on machines without Docker.
- **Model endpoints.** Any OpenAI-compatible endpoint: a local runtime for private programs, or a remote provider only when the operator saves it with explicit permission. The remote permission is a saved property of the endpoint, not a per-prompt guess.
- **Network identity.** One optional VPN profile globally and optional per-scope overrides, so different scopes never share an identity by accident.
- **Remote access is absent by design.** The dashboard and its API listen on loopback (`8787` for the local API, `8790` for the UI in the current build). There is no cloud control plane and no inbound remote administration.

## Limits and failure modes

Good architecture is honest about where it bends.

- **The model can be wrong.** It can misread a page, form a bad hypothesis or waste budget. The verifier catches unsupported claims, the dossier records open questions and coverage gaps, and the operator can steer. A better model makes Hackbot better; it does not make the guardrails optional.
- **If the model endpoint fails, the run stops.** Pre-flight refuses to start; mid-run failures pause rather than improvising with a different model.
- **If a control blocks the work,** Hackbot backs off and reports the area as blocked. It does not route around the control.
- **If an optional tool is missing,** the run continues with fallbacks and records the gap.
- **If the verifier cannot establish a required gate,** the candidate goes to needs manual - or is rejected if replay fails. It is never upgraded by default.
- **If the operator is unavailable,** human tasks wait, then expire; the run parks with the open question saved and can resume later.
- **Black-box limits are real.** Hackbot only knows what a user can observe. Server-side logic that leaves no observable trail stays in coverage gaps unless a black-box test can reach it.
