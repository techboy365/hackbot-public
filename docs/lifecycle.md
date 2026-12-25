# Lifecycle

**Six stages, one continuous loop.**

A Hackbot run is not a scan pipeline. It is the work a careful pentester does - register, log in, learn the product, test hypotheses, prove what is real, remember what was learned - compressed into one autonomous loop that is driven by the model and bounded by the harness.

> **Status.** Design preview. The stages below describe how the engine works as designed and built in the private build. See [roadmap.md](roadmap.md) for what ships in the public source and when.

**Contents:** [At a glance](#lifecycle-at-a-glance) · [Register](#01--register) · [Authenticate](#02--authenticate) · [Understand](#03--understand) · [Test](#04--test) · [Verify](#05--verify) · [Learn](#06--learn) · [The persistent dossier](#the-persistent-dossier) · [A worked sequence](#a-worked-sequence) · [Stopping, resuming and steering](#stopping-resuming-and-steering) · [What a finished run leaves behind](#what-a-finished-run-leaves-behind)

## Lifecycle at a glance

<p align="center">
  <a href="assets/lifecycle.html"><img src="assets/lifecycle.png" alt="Hackbot lifecycle: six stages - Register, Authenticate, Understand, Test, Verify and Learn - around a persistent per-scope dossier; what was learned in Learn feeds the next pass in Test." width="100%"></a>
</p>

<p align="center"><sub>Static diagram: <a href="assets/lifecycle.png">lifecycle.png</a> (<a href="assets/lifecycle.svg">SVG</a>) · Zoomable, with notes: <a href="assets/lifecycle.html">lifecycle.html</a></sub></p>

| # | Stage | Guided by | You get |
| --- | --- | --- | --- |
| 01 | **Register** | Brain + harness | A working test account, sealed in the encrypted vault |
| 02 | **Authenticate** | Brain + harness | One unified auth state per account, mirrored into the dossier |
| 03 | **Understand** | Brain + knowledge | A persistent, evidence-linked model of the application |
| 04 | **Test** | Brain + tools | Candidates with replayable evidence |
| 05 | **Verify** | Independent verifier | Verified findings, honest leads, or silence |
| 06 | **Learn** | Harness + knowledge | A sharper next pass |

The stages are the backbone of the loop, not a waterfall. Understanding keeps improving while testing; failed tests feed learning immediately; verification can send the agent back to test a narrower hypothesis; and the whole loop reads from and writes to the same per-scope dossier.

## 01 · Register

*Goal: become a real user of the application.*

Scanners rarely register. Hackbot does, because most of what matters sits behind an account and because black-box means seeing the product the way a customer does.

**What happens**

1. The model reads the assignment and the current dossier to find the signup entry point and its rules.
2. It opens the signup flow in the scoped browser, fills it out and submits it.
3. When the flow needs something Hackbot cannot manufacture - a real inbox, a phone number, an invite code, an OTP - it raises a human task with exactly what it needs and why.
4. Generated passwords are handled by the harness and placed directly in the encrypted vault; they are never shown to the model or written to the dossier.
5. Hackbot confirms the account actually works - logs in, reaches a logged-in page, checks for an activation email if it has access to the inbox - before calling registration complete.
6. What it learned about the flow (fields, validation, verification steps, invite requirements) is written to the `registration` section of the dossier as observations.

**Good to know**

- If self-registration is closed, that is recorded as a fact about the app, and the stage asks the operator for an account label instead of forcing the issue.
- It will not create accounts in bulk, bypass invite codes, or evade anti-automation controls on the signup form. A CAPTCHA is a human task.
- Accounts it creates are labelled and scoped. Deleting the scope removes what it owns.

**Leaves behind:** a working account; credentials and any TOTP seed in the vault; registration facts in the dossier.

## 02 · Authenticate

*Goal: know exactly who Hackbot is inside the application at any moment.*

**What happens**

1. Hackbot logs in with the account's vault credentials through the real login form, and records the login method.
2. It documents the session: how it is established, how long it lasts, how it is refreshed and what happens on logout.
3. It maps roles and permissions where it can do so from its own accounts. If the scope's rules provide two accounts (A and B), the second account is registered and authenticated the same way.
4. It reconciles what it found into **one authoritative auth state per account**: configured, session valid or expired, role and privileges, scope.
5. The auth state is mirrored into the `authentication` and `authorization` sections of the dossier.

**Good to know**

- "Log in and see a dashboard" is not authentication understanding. The stage exists so later tests know which account holds which session, which role it has, and when a session has silently expired.
- A session that expires mid-run is refreshed from the vault and the auth state is updated; tests do not accidentally run unauthenticated.
- Every login attempt is still scope-checked, rate-limited and audited, and is policy-governed like any other action.

**Leaves behind:** unified auth state per account; login and session facts; role observations; any second account the scope calls for.

## 03 · Understand

*Goal: build the map the tests come from.*

This is the stage that separates Hackbot from an agent with a shell. Before full-depth testing - and continuously while it tests - the model builds a structured model of the application.

**What happens**

1. **Surface** - pages, API endpoints, JavaScript-discovered routes, parameters, third parties and technologies. Recon adapters and the real browser contribute observations.
2. **Journeys** - the paths a user actually takes: onboarding, the core action, settings, billing, sharing, exports.
3. **Rules and invariants** - what must always be true in this product: prices come from the server, a workspace's data is visible only to its members, a discount cannot exceed the total, an approval needs two different roles. These are written as `workflows` and `controls` entries, and the most promising ones become hypotheses.
4. **Controls** - WAF, CAPTCHA, rate limits, CSRF protection, security headers, email verification. Controls are recorded as facts to respect, not obstacles.
5. **Open questions** - things the app contradicts or does not reveal. These become the agenda for further investigation.
6. Every entry gets a status, confidence, provenance, evidence references and freshness, and is written through the Knowledge tools.

**Good to know**

- Understanding uses reads: browsing, observing responses, reading client code the app serves. It does not send attack payloads - that is the next stage.
- The dossier is not a one-time artefact. Every stage writes to it; testing keeps refining it.
- An entry can be marked stale when later evidence contradicts it. Stale facts are revalidated, not trusted.

**Leaves behind:** assessment-scoped application knowledge - components, journeys, registration, authentication, authorization, workflows, controls, observations, open questions.

## 04 · Test

*Goal: turn understanding into small, safe, falsifiable actions.*

**What happens**

1. The model picks the next hypothesis from the dossier: *"transferring a project to a team calls an endpoint that takes a team id; maybe it accepts a team the caller does not belong to."*
2. It states the falsifier - what result would prove it wrong - and chooses one action: an HTTP request, a browser interaction, a recon command, a sandboxed script.
3. The call goes to the harness. Scope, policy and budgets are evaluated; allowed calls execute; refused calls come back with a plain reason.
4. The result returns to the model as the next message. Observations update the dossier; promising signals are captured by the harness as evidence and submitted to the verifier as candidates.
5. The model keeps one safe, minimal proof in mind: a canary in its own account, a differential response, a blind callback. It does not take customer data, does not spray and does not brute force.

**Guardrails you can feel from the outside**

- **Every call crosses the chokepoint.** There is no tool that talks to the target directly.
- **Read-only by default.** State-changing tests require the explicit scope flag, run only on accounts Hackbot created, and use canary objects.
- **Rate limits and backoff.** Per host and global. A WAF challenge or 429 pauses the scope and records the control.
- **Budgets.** A run cannot loop forever; time, turn, token and (where set) spend limits end it cleanly.
- **Failure memory.** An action that failed for a reason already recorded is not repeated blindly. The model is expected to change conditions or move on.

**Leaves behind:** evidence bundles; candidate records awaiting verification; updated dossier entries; classified failures.

## 05 · Verify

*Goal: decide what is actually true.*

Nothing becomes a finding because the model is excited about it. When a candidate is submitted, the independent verifier takes over.

**What happens**

1. The verifier reads the **evidence bundle** - requests, responses, hashes, the account used, the scope, the control requests, and the replay tape. It does not read the model's mind.
2. It runs the gates in order, applying the ones required for the candidate's class and recording which were applied: **reproducible** (replay 3/3 with the same status, body hash and length), **differential** (a control without the probe behaves differently), **out-of-band** (a callback proves blind classes), **ownership** (account B sees account A's canary, or does not as claimed), **impact** (one sentence describing what is read, changed or executed, for whom, at what scale), and **novelty** (not our duplicate, not public, not an excluded class).
3. The first failed gate ends the candidate.
4. The result is exactly one of three statuses:
   - **verified** - every required gate passed from replayed evidence;
   - **needs manual** - the signal reproduced, but a person must judge impact or complete a manual step that cannot be automated; the lead carries its evidence and the reason it needs a human;
   - **rejected** - did not reproduce, was noise, failed a gate or duplicated an existing record. Rejected candidates stay out of the report.
5. Rejected and verified records update duplicates in place: running the same target again updates the record rather than creating another one.

**Good to know**

- The model cannot set, influence or override a status. It can submit evidence; the verifier decides.
- A gate that does not apply to a class is recorded as not applied, never as passed.
- Out-of-band, ownership and impact testing may require a manual step or an operator-configured callback for some classes; until that proof exists, the candidate is needs-manual, not verified.

**Leaves behind:** verified findings for the report; needs-manual leads for the review queue; rejected records for deduplication and false-positive measurement.

## 06 · Learn

*Goal: make the next pass sharper than this one.*

**What happens**

1. **Failures are classified deterministically** - blocked by a control, needed a human, wrong assumption, insufficient permission, transport error, duplicate - and stored in the dossier and failure memory. An unchanged failed action is blocked from blind retry within the run and in later runs.
2. **Stale facts are flagged.** If evidence contradicted an entry, it is marked stale or needs revalidation so the next run checks it instead of trusting it.
3. **Coverage is recorded.** Areas tested, areas not reached, areas blocked by a control, hypotheses left unproven - all go into `assessment_areas` and open questions.
4. **The loop feeds itself.** If budget and conditions allow, the model goes back to test with what it just learned. What it does not finish this run persists for the next.

**Good to know**

- Learning is not fine-tuning. It is structured memory in the scope's dossier: facts, failed attempts, coverage and open questions. No model weights are trained, and no knowledge crosses into another scope.
- A changed condition can lift a failure block - a new session, a new account, a changed workflow - and the reason is recorded.

**Leaves behind:** updated failure memory; revalidation flags; coverage map; the next run's starting point.

## The persistent dossier

Every stage reads from and writes to the same per-scope store. It is what survives context compaction, checkpoints, restarts and later runs.

| Track | What persists | Who uses it |
| --- | --- | --- |
| **Application knowledge** | Components, journeys, auth, authorization, workflows, controls, observations, failures, open questions, coverage - with provenance and freshness | All stages |
| **Encrypted vault** | Passwords, sessions, tokens, TOTP seeds | Register, Authenticate, tools at call time |
| **Unified auth state** | One per-account record: configured, session, role, scope | Test (needs an identity), Verify (ownership), Report |
| **Failure memory** | Classified failed attempts and block state | Test, planning |
| **Workspace notes** | Plans, caveats and working state across compaction | Brain |
| **Evidence store** | Captured requests and responses, hashes, replay tapes | Verify, Report |

Scope isolation is not a convention: it is how the store is keyed. Alpha knowledge is invisible to beta.

## A worked sequence

*Illustrative - a generic team-collaboration app, not a real target. The point is the shape of the work, not the specifics.*

1. **Register.** Hackbot finds `/signup`, fills the form, confirms the account through an emailed link (asking the operator for the inbox confirmation if it has no mailbox), and seals the generated password in the vault. The dossier gains: signup takes an email and password, requires email confirmation, new accounts land in a personal workspace with the "member" role.
2. **Authenticate.** It logs in, notes an httpOnly session cookie, a two-hour idle timeout, and that logout invalidates the cookie. A second account is registered under the scope's `account_b` label. Auth state now shows two accounts, both member role.
3. **Understand.** Browsing the app fills the dossier: projects belong to a workspace; an invite form sends a tokenised link; project settings call `PATCH /api/projects/:id` with `{name, teamId}`; the UI shows only teams the account is a member of. An invariant is recorded - *a project may only be assigned to a team the caller belongs to* - and becomes a hypothesis.
4. **Test.** Account A creates a project with a harmless name and a team "Alpha". Account B creates a team "Beta" and selects a canary project of its own. The model tries assigning its project to the other account's team id. One request, with evidence captured at the chokepoint.
5. **Verify.** The response claims success. The verifier checks: replay 3/3 returns the same body; a control without the team id does not; a fresh read from the dossier-linked page shows account A's project listed in Beta's team - an ownership boundary crossed; novelty finds no duplicate. **Verified**, with a one-sentence impact and a canary, not a third party's project. If account B's read shows nothing, the candidate is **rejected** and the invariant stays intact.
6. **Learn.** A separate attempt to invite an email at a domain the signup rejects fails with a validation error, classified as "validation rule, not a bypass"; the block is recorded so the next run does not retry it. The dossier now knows the invite rules, and the coverage map notes that billing was out of budget.

## Stopping, resuming and steering

- **The kill switch.** Creating the `STOP` file or hitting per-scope stop halts before the next request. State at the last checkpoint is intact.
- **Interruptions.** Ctrl-C finishes the current request and saves. A machine restart, a closed browser or a budget limit leaves the run in an interrupted state, not a corrupt one.
- **Resume.** Picking the run up continues from the record: the dossier, auth state, failure memory, evidence and the model's current plan.
- **Wait for a human.** When a task is open, the run parks rather than improvising around it. An unanswered task expires and the run remains resumable.
- **Steering.** The operator can add a note or objective, answer a task, apply a review decision to a needs-manual lead, or stop a scope. Every action is recorded in the audit trail.

## What a finished run leaves behind

- **A report** with verified findings, needs-manual leads, coverage gaps and new surface since the last run - and no rejected candidates.
- **A dossier** that makes the next run faster and sharper.
- **An evidence store** that lets a human re-check every claim.
- **An audit trail** of what was asked, allowed, refused and answered.

The next run on the same scope does not start from zero. That is the point.
