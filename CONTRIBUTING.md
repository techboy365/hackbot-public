# Contributing

Hackbot is in **design preview**. This repository holds the vision, architecture, security model, roadmap, diagrams and brand - not code yet. The source is being prepared for release, and the contribution model will be published with it.

## Today

There is no code here to change. What is genuinely useful right now:

- **Read and check the design.** If something in the docs contradicts itself, overclaims, or hides a limit, open an issue naming the file and section.
- **Push on the security model.** The threat model is on paper on purpose. [docs/security-model.md](docs/security-model.md) and [docs/architecture.md](docs/architecture.md) are the places to look for a chokepoint, a policy rule or a verification step that can be bypassed. If you find one, describe the scenario.
- **Tell us what's missing for your programs.** What would you need before you would point Hackbot at a `.scope` and trust it? Bug-class coverage, report fields, workflow features, policy rules. Open an issue with the program type and the gap.
- **Report asset problems.** Broken links, unreadable diagrams on a specific viewer, or brand usage that breaks the rules in [docs/brand.md](docs/brand.md).

Not useful today: pull requests adding an implementation, vendored code, or model prompts. There is no source tree to attach them to.

## Reporting a vulnerability in Hackbot

Never open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md).

## Prohibited use

Hackbot is for testing systems you own or have explicit written permission to test. Do not use this repository's assets, examples or future code to target systems you are not authorised to test. Configurations or contributions aimed at scope bypass, WAF or CAPTCHA evasion, credential stuffing, mass exploitation, brute force or denial of service will not be accepted.

## When the source opens

These are the rules we intend to apply, published now so there are no surprises (the final version will live here and in [docs/governance.md](docs/governance.md)):

- **Discuss first for anything large.** Open an issue or an RFC in `docs/rfcs/` before writing a major feature, a new tool adapter or a change to the policy matrix or verification gates. Details of the RFC path are in the governance placeholder.
- **Small, focused pull requests.** One concern per pull request. Describe the behaviour change and how you tested it.
- **Tests and offline defaults.** New behaviour needs offline tests. A change to the verifier, scope matching, policy or redaction needs a test that fails without it. Tests must run without network access or model calls.
- **No silent network or installs.** Hackbot runs as the user and installs nothing unless explicitly asked. Contributions that phone home, use telemetry, download at import time or run commands through a shell need a strong reason and review.
- **Model-agnostic.** Nothing may depend on one model vendor. Anything that improves results by changing prompts or model behaviour alone is not a substitute for a behavioural test.
- **Honesty rules are not negotiable.** No change may make a finding reportable without passing verification, let a model set a verdict, add evasion, or claim zero false positives.
- **Sign-off.** We intend to use the Developer Certificate of Origin (`Signed-off-by`), not a copyright assignment.
- **Conduct.** Be direct, be kind, argue about the code and the evidence. A code of conduct will be published with the source.

## Licence direction

The direction is open core: the engine, harness, verifier, CLI and local dashboard are planned to be open source, with a paid hosted platform for teams planned on top. Final licence terms have not been chosen. Contributions are accepted only under the licence in effect when the source is released. See [docs/license.md](docs/license.md).

## Where to read next

- [docs/governance.md](docs/governance.md) - governance placeholder
- [docs/roadmap.md](docs/roadmap.md) - phases and readiness gates
- [docs/vision.md](docs/vision.md) - what Hackbot is trying to be
