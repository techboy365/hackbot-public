# Vision and principles

**Hackbot is an open-source autonomous black-box pentesting agent that understands an application before it tests it.**

It is built for the work scanners cannot reach and for the discipline autonomous agents usually lack: learning how a product actually works, testing it the way a careful senior pentester would, and proving every finding before calling it a bug.

> **Status.** Design preview. The engine exists as a working private build and is being hardened for release. This page describes what Hackbot is meant to be and the rules it is held to. Phase labels for delivery are in [roadmap.md](roadmap.md).

## The problem

Security testing has two well-worn extremes, and both hit a ceiling.

**Scanners are broad but shallow.** They fire signatures at everything on a list. They are excellent at finding the known, the templated and the surface. They cannot read a signup flow and notice that confirmation is bound to an email you can change. They cannot infer that because account A can move a project into a team, the same action might accept a team it does not own. They do not carry a model of your application from one run to the next, so the second run is a rerun, not a follow-up.

**LLM wrapper agents are curious but undisciplined.** Give a model a shell and a target and it will find real things. It will also loop on the same failed payload, drift outside scope when a redirect surprises it, mistake a 200 response for a vulnerability, treat a CAPTCHA as an obstacle to defeat, and forget everything when the context window closes. Without a harness, autonomy is a safety liability, and without a verifier, every output is an opinion.

**Human pentesters are the standard, and they are scarce.** A good pentester starts by reading the product like a user, registers an account, learns the roles, the workflows and the business rules, forms hypotheses, and proves them with the smallest possible action. They keep evidence and write down what they could not prove. That work is expensive, slow to repeat, and the knowledge usually leaves when the engagement ends.

Hackbot is built to sit where neither scanners nor raw agents do: **the depth of a senior pentester, the durability of a system, and the guardrails that make autonomy safe to point at a real target.**

## The standard

The test for every design decision is a simple question:

> *Would a careful pentester with thirty years of experience do it this way - and would they be able to defend it to the program owner whose application they are testing?*

That standard shows up as concrete behaviour:

- **Read before you probe.** Map the product, its flows and its controls first.
- **Use it as a customer would.** Register a real account through the real browser, not a forged session or a scraped token.
- **Think in hypotheses.** *Because the app does X, then Y might be possible; here is how I would prove it and here is what would prove me wrong.*
- **Prove the capability, not the damage.** A canary record in your own account, a blind callback, a difference from a control - never customer data, never "let's see how many records we can pull".
- **Stay inside the lines.** Scope, policy, rate limits and program rules win over curiosity. If a control steps in, stop and reassess.
- **Write it down so it can be checked.** Every claim is tied to what was sent and what came back, and what could not be proven is labelled as unproven.
- **Never inflate.** A clean result is a result. A maybe is a maybe. A bug is a bug only when the evidence says so.

## Principles

These nine principles are the document's spine; the other docs refer back to them by name.

**1. Understand first, test second.** Knowledge of the application is the root of good tests. Hackbot builds an assessment-scoped dossier of components, journeys, registration, authentication, authorization, workflows, controls and invariants before testing at full depth, and keeps it current while testing. Tests come from the dossier, not from a payload list. → [Architecture § Application knowledge](architecture.md#application-knowledge)

**2. One agent loop, not a scan pipeline.** The LLM is both the brain and the driver. It decides what to investigate next and calls typed tools directly. The harness does not script its agenda. → [Architecture § The agent loop](architecture.md#the-agent-loop)

**3. The harness owns the boundaries.** Scope, policy, budgets, rate limits, secret redaction, evidence capture, audit and the kill switch are not instructions to the model. They are mechanisms the model cannot talk its way past. The harness is silent during normal work and speaks only when it blocks a call or needs a human. → [Security and scope model](security-model.md)

**4. Evidence outranks assertion.** No finding is a bug because a model says so or because a tool returned a promising response. An independent verifier replays the evidence and owns every verdict. → [Architecture § Independent verification](architecture.md#independent-verification)

**5. Scope is enforced, not requested.** A scope file, an ownership attestation and an allowlist are prerequisites to running. Enforcement lives on the wire, at one chokepoint every tool has to pass. → [Security and scope model § Scope enforcement](security-model.md#scope-enforcement)

**6. No evasion, ever.** Hackbot does not bypass WAFs, CAPTCHAs, bot controls or authentication boundaries. It detects a control, classifies it, backs off, and asks you if a human step is needed. Evasion is a named `never` rule, not a setting. → [Security and scope model § Policy matrix](security-model.md#policy-matrix)

**7. Prove without harm.** Tests are read-only by default. State-changing tests require explicit flags, run only on accounts Hackbot created, use canary objects instead of real user data, stop at the first proof and revert where they can. → [Security and scope model § Proof without harm](security-model.md#proof-without-harm)

**8. Remember everything useful.** Credentials, auth state, app knowledge, failure memory and evidence persist per scope across context compaction, restarts and later runs. A second run should be a sharper version of the first, not a rerun. → [Architecture § Memory, auth and secrets](architecture.md#memory-auth-and-secrets)

**9. Be honest about what was found - and what was not.** No zero-false-positive claim. Zero unverified findings presented as bugs. Verified, needs-manual and rejected are kept strictly apart, and coverage gaps are reported as gaps. → [Security and scope model § Honest claims](security-model.md#honest-claims)

## What Hackbot is not

Clarity about non-goals is part of the design.

- **Not a scanner.** Hackbot can use recon and template tools as one input among many, but no fixed phase pipeline runs behind its back. If it comes to look like your scanner suite, it has failed at its main idea.
- **Not an exploit framework.** There is no mass exploitation, no weaponised payload library, no persistence. Single-instance, non-destructive validation of one finding is the outer edge, and it is policy-governed.
- **Not a WAF bypass kit.** Evasion is not a setting. Requests to add it will not be accepted.
- **Not "fully autonomous" in the marketing sense.** It works autonomously for long stretches inside an authorized scope, and it stops for the things that genuinely need a person: scope, ownership, a real email address, an OTP, a CAPTCHA, consent, and the judgement calls on needs-manual leads. Human-in-the-loop is a feature, not a gap.
- **Not a bug bounty money machine.** Bug hunting is probabilistic. Hackbot cannot promise it will find something on any given target, and it does not claim a zero-false-positive rate.
- **Not a replacement for authorization.** A scope file and attestation are the operator's responsibility. No link, redirect, certificate or guess is ever treated as authorization.

## Who it is for

- **Security teams** testing their own products and needing a repeatable first pass that brings them evidence - and the gaps it could not close - rather than alerts.
- **Pentesters and consultancies** who want the reconnaissance, the reasoning and the evidence trail accelerated, with the human focus kept on the hard judgement calls.
- **Bug bounty hunters** working to program rules who want an agent that reads the scope carefully, respects the rules, and does not get them banned.
- **Labs, range authors and researchers** who want to measure agents on the things that matter - understanding, verification and honesty - not on template counts.

Hackbot starts **black-box**: it only knows what a registered user can observe from the outside. White-box, source-aware modes are not a starting point; they are a possible later direction, and only if they keep the same evidence rules.

## Where it is going

The long-term shape is straightforward:

1. **A credible open-source core.** An agent anyone can run locally, with a harness they can read and a verifier they can test.
2. **Depth that compounds.** Application understanding, encrypted credentials, unified auth state and failure learning turning each run into a better next run.
3. **Measured parity with good humans.** Not on a leaderboard of memory recall, but on a practice range with known bugs, known false-positive traps and known out-of-scope traps, with the benchmark published so others can check it.
4. **Teams and scale.** Multi-scope scheduling, review queues and reporting that fits how security teams work.
5. **Sustainability.** Open core, with a paid hosted platform for teams planned on top, so the default stays local and the project can keep going.

The phases, exit criteria and non-goals are in [roadmap.md](roadmap.md). The licence direction is in [license.md](license.md).

## What Hackbot will never do

- Bypass a WAF, CAPTCHA or bot control.
- Run credential stuffing, password spraying, mass exploitation, brute force or denial of service.
- Mark a finding as verified without independent, replayable evidence.
- Treat the model's confidence as evidence.
- Report a rejected candidate as a finding.
- Send secrets to a model endpoint without explicit permission for that endpoint.
- Scan the internet or anything outside the scope you attested to.
- Claim a zero-false-positive rate.
