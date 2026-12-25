# Governance

> **Placeholder.** Hackbot is in design preview. There is no source code in this repository yet, so the formal governance model is not in force. This page says how decisions are made today and what we intend to publish with the source. It is not a legal document.

## Today

- **Maintainer-led.** The project is maintained by its founder-maintainer. Design decisions are made in the open through issues and pull requests on this repository, and the maintainer has the final say.
- **Design review is the contribution.** The most useful input right now is challenge to the [vision](vision.md), [architecture](architecture.md), [security model](security-model.md), [lifecycle](lifecycle.md) and [roadmap](roadmap.md). If a security promise has a hole in it, or a claim is not true, that is a governance-relevant issue.
- **Changes to these documents** go through a pull request that states what changed and why. Changes to safety invariants (see below) need a public rationale.
- **No code contributions are accepted yet.** [CONTRIBUTING.md](../CONTRIBUTING.md) explains what is useful now.

## Safety invariants

Some decisions are not ordinary feature choices. The following are the project's safety invariants; changing one is a major governance decision, not a refactor:

1. **Scope is enforced on the wire**, at one chokepoint every target-facing tool must pass.
2. **The model never sets a verdict.** Only the independent verifier writes a finding status, from replayable evidence.
3. **Rejected candidates never enter a report**, and needs-manual is never presented as verified.
4. **No evasion.** WAF, CAPTCHA and bot-control bypass stays a `never` rule.
5. **No mass exploitation, credential stuffing, brute force or denial of service.**
6. **Secrets stay sealed.** No vault content in prompts, knowledge, evidence, logs, live feed or reports.
7. **State-changing tests** stay off by default, behind flags and approval, on accounts Hackbot created, with canary data.
8. **No Hackbot-operated service is required** to use the open-source core.
9. **Honest claims.** No zero-false-positive claim; no capability claim without something testable behind it.

A pull request that weakens an invariant will not be merged. A proposal to change one must say which invariant, why, what replaces it and how the replacement is enforced and tested, and it needs the maintainer's explicit approval recorded in the pull request.

## What will be published with the source (Phase 1)

We intend to publish, before or with the first source release:

- **Roles.** Maintainer, committers (merge rights scoped by area), and contributors. How people move between roles.
- **RFC process.** A `docs/rfcs/` directory with a lightweight template for major changes: new tool families, policy-matrix changes, verification-gate changes, architecture changes, public API changes, anything that touches an invariant. Roughly: open a pull request adding the RFC, public comment period, maintainer decision recorded in the document, then implementation. Small fixes do not need an RFC.
- **Decision records.** Short, dated records for decisions that would otherwise be re-argued, stored with the docs.
- **Review rules.** At least one maintainer approval for any merge; independent review plus targeted tests for changes to scope matching, policy, redaction, the chokepoint, the verifier and the vault.
- **Releases.** Semantic versioning, a changelog, signed tags, and release criteria tied to the same offline test suite that runs in CI.
- **Security process.** Private reporting as in [SECURITY.md](../SECURITY.md), a coordinated disclosure window, and advisories for fixed vulnerabilities.
- **Code of conduct.** A standard contributor covenant with a private reporting path.
- **Licence and contribution terms.** See [license.md](license.md); contributions under the Developer Certificate of Origin (sign-off), no copyright assignment.
- **Brand and trademark use.** See [brand.md](brand.md): the mark and name may be used to refer to the project and to link to it, not to imply endorsement or to name a modified fork in a confusing way.

## How disagreements are handled

- **Facts first.** Most disagreements are about what the code does or what the evidence shows. Tests, reproductions and documented evidence settle those.
- **Safety beats features.** If a feature cannot be built without weakening an invariant, the feature is declined or reshaped.
- **Honesty beats positioning.** If a claim cannot be supported by a mechanism and a test, the claim is removed rather than softened.
- **The maintainer decides after the argument is on the record.** The reasoning is written down in the issue, pull request or RFC so people can see why.

## Changes to this page

This placeholder will be replaced by the full governance document when the source is released. Until then, material changes are made by pull request and noted in the pull request description.

**Related:** [CONTRIBUTING.md](../CONTRIBUTING.md) · [SECURITY.md](../SECURITY.md) · [License direction](license.md) · [Roadmap](roadmap.md)
