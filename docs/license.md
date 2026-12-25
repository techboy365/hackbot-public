# License and open-core direction

> **This page is a statement of direction, not a licence and not legal advice.** No final licence has been chosen or published. The repository currently contains documentation, diagrams and brand assets only. When the source is released, the controlling terms will be the `LICENSE` file in the repository root.

## The direction: open core

Hackbot plans to be **open core**:

- **The core is open source and self-hostable.** The engine, the harness, the independent verifier, the CLI, the local dashboard and the documentation are intended to be released under an open-source licence that protects the community's right to use, inspect, modify and self-host them.
- **A hosted platform is planned on top.** A paid, managed Hackbot for teams - hosting, shared review queues, reporting, retention and support, as sketched in [roadmap Phase 5](roadmap.md#phase-5--hosted-platform) - is the intended way the project sustains itself.
- **Self-hosting stays first-class.** Using Hackbot locally should never require an account with us, a paid plan or a Hackbot-operated service. No capability should be moved out of the open core to create demand for the hosted product.

This is the same model many infrastructure tools use: the software is free and open; convenience, operations and collaboration at team scale are paid.

## What is planned to be open

| Component | Planned status |
| --- | --- |
| Agent loop, harness, scope chokepoint, policy engine | Open source |
| Independent verifier and gates | Open source |
| Application knowledge layer, vault, unified auth state, failure learning | Open source |
| CLI, local dashboard and API | Open source |
| Tool adapters and sandbox integration | Open source |
| Documentation, diagrams and brand assets | In this repository; see [brand.md](brand.md) for usage |
| Hosted, managed service for teams | Paid, planned - not open source |

Optional third-party tools that Hackbot can drive (recon utilities, template engines and similar) are **not** part of Hackbot and are not redistributed with it. They are installed by you, under their own licences, and are subject to the rules of the program you are testing.

## What is not decided

- **The exact open-source licence.** It will be an OSI-approved licence, chosen and published before the first source release in [Phase 1](roadmap.md#phase-1--open-source-core), together with the licence of any first-party code that is not part of the open core (if any).
- **The hosted platform's existence, features, pricing and terms.** It is a direction, not an offer. Before anything is sold, its data handling, retention, export and exit terms will be documented.
- **Trademark policy.** A short, plain-language policy on use of the Hackbot name and brand mark will accompany the source. Today, see [brand.md](brand.md).
- **Contribution licensing details.** The intent is contributions under the Developer Certificate of Origin (sign-off), without copyright assignment. The final terms will be in [CONTRIBUTING.md](../CONTRIBUTING.md) with the source.

## What this means for you today

- **Cloning this repository:** you are welcome to read, quote, link to and share the design documents and diagrams with attribution. The brand assets are provided for use in accordance with [brand.md](brand.md). Because no licence file is present yet, do not assume broader rights than that until the source release publishes the terms.
- **Commercial use of the planned core:** the open-source licence chosen at Phase 1 will define it. The intent is that the core is genuinely usable, including by consultancies and companies, not crippled.
- **Building on the design:** if you want to implement your own tool from these ideas, talk to us first - attribution and a link back are appreciated, and the name and mark are not part of any open licence.

## Why this direction

- **Trust needs inspectability.** A tool that guards scope, secrets and verification has to be auditable by the people who point it at their applications. The core must be open.
- **Local-first is the product.** The most private, cheapest and most trustworthy version of Hackbot is the one that runs on your machine. It stays complete.
- **Sustainability.** An honest security tool that promises no evasion and no zero-false-positive marketing will not fund itself from marketing budgets. A hosted product for teams that want operations and collaboration is the honest way to pay for the work.
- **No bait-and-switch.** The open-core boundary is stated now, before there is anything to buy, so nobody is surprised later.

## Third-party and legal notes

- Hackbot uses third-party open-source libraries and optional tools under their own licences. Their licences govern their use.
- Using Hackbot does not give you permission to test any system. Authorization comes from the system owner; see [security-model.md](security-model.md#authorization-first).
- Nothing on this page or in this repository is legal advice. For any commercial or compliance decision, consult your own counsel.

## Related

- [Roadmap](roadmap.md) - when licence finalisation happens (Phase 1 exit criteria)
- [Governance placeholder](governance.md)
- [Contributing](../CONTRIBUTING.md)
- [FAQ](faq.md#roadmap-licence-and-contributing)
