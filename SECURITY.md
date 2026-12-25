# Security policy

Hackbot is a security testing tool, so we hold its own security to the same standard we expect from the product: scope enforced, evidence-backed, honest about limits.

This repository is currently a **design preview**. It contains documentation, diagrams and brand assets only, with no application code. The policy below applies to Hackbot itself once source is released, and to any published assets in this repository today.

## Reporting a vulnerability in Hackbot

**Do not open a public issue for a suspected vulnerability.**

Use GitHub's private vulnerability reporting on this repository (the **Report a vulnerability** button under the **Security** tab once it is enabled), or contact the maintainer through the private channel listed on the repository profile. A dedicated security contact will be published before the first source release.

A useful report includes:

- what you tested and the exact version or commit;
- the impact you believe it has, and who is affected;
- the smallest reproduction you can give (request, command, scope file excerpt or config), with secrets removed;
- any conditions that matter (operating system, model endpoint, sandbox on or off);
- whether you have shared the report elsewhere.

Please give us a reasonable window to fix the issue before publishing details. We will acknowledge your report, tell you whether we can reproduce it, keep you updated while we work on a fix, and credit you when it is published unless you ask us not to.

## What is in scope

Anything that breaks one of Hackbot's safety promises or the security of the people running it. Examples:

- **Scope or policy bypass** - a request reaching a host that is not in scope (including through redirects, DNS, the browser, an external CLI tool, a proxy or the network mode), or a named `never` action running anyway.
- **Chokepoint or egress escape** - traffic leaving the machine outside the audited path.
- **Verification bypass** - a finding being marked verified without passing the independent verifier, or the model setting a verdict.
- **Secret exposure** - vault keys, credentials, session tokens, TOTP seeds or authentication headers appearing in prompts, logs, knowledge entries, evidence bundles, reports, the live feed or a model request.
- **Cross-scope leakage** - knowledge, memory, credentials or evidence from one scope being visible in another, or a scope-owned token authenticating against a different scope.
- **Local exposure** - the dashboard or its API listening beyond loopback, missing an authentication boundary, or accepting requests that should be refused.
- **Unsafe defaults or install** - running as root or installing packages without explicit consent, path traversal in scope or report names, or update and install flows that can be redirected.
- **Kill switch failure** - `STOP` or a per-scope stop not being respected before the next request.
- **Verifier evasion** - a class of false evidence that reliably passes verification as a real finding.

## What is not in scope here

- **Findings against third-party systems obtained with Hackbot.** Using Hackbot against systems you do not own or have written permission to test is prohibited and is not a vulnerability in Hackbot. Send those reports to the affected organisation.
- **The fact that a test payload was sent to an in-scope target you authorised.** That is the product.
- **Local settings that require the attacker to already control your machine or user account** (for example, a modified Python interpreter, a tampered `path` or a stolen vault key), unless you can show it leads to something beyond that level of access.
- **Missing hardening without a demonstrated impact**, automated scanner output with no reproduction, and out-of-date dependency reports where the vulnerable path is not reachable.
- **The model saying something wrong.** A model can hallucinate. If a model output alone causes a verdict or a reportable finding, that is in scope - report it. If it only produces a bad sentence in chat, it is not.

## Our commitments

- **No zero-false-positive claim.** We measure our own false positives against safe controls and will publish how we do it. A single unverified finding presented as a bug is a defect worth reporting.
- **No evasion.** Hackbot does not bypass WAFs, CAPTCHAs or bot controls. Requests to add evasion will not be accepted.
- **Secrets stay sealed.** See [docs/security-model.md](docs/security-model.md) for how credentials, auth state and evidence are isolated.
- **Human steps stay human.** OTPs, CAPTCHAs, consent and real contact details are requested from the operator through audited cards; they are not bypassed.

## Safe harbour

We will not pursue action against researchers who:

- only test against systems they own or are explicitly authorised to test;
- make a good-faith effort to avoid privacy violations, data loss and service disruption;
- stop as soon as they confirm a vulnerability, do not exfiltrate or retain data beyond what is needed to prove it, and do not use it for anything other than the report;
- report privately and give us reasonable time before disclosure.

## More reading

- [Security and scope model](docs/security-model.md)
- [Architecture](docs/architecture.md)
- [Policy matrix](docs/security-model.md#policy-matrix)
- [Scope enforcement](docs/security-model.md#scope-enforcement)
