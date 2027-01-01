# Agentic Engineering Framework

The **Agentic Engineering Framework** is an agent-independent framework for governing and supporting AI-assisted software engineering across projects.

This repository is the framework's **implementation home**. It is separate from the repository that records the project's design decisions.

## Canonical project repositories

This project currently uses exactly two canonical repositories:

1. **Implementation:** this repository — [Agentic-Engineering-Framework](https://github.com/delaostia121/Agentic-Engineering-Framework).
2. **Design record:** [Agentic-Framework-Development](https://github.com/delaostia121/Agentic-Framework-Development) — the authoritative record of established decisions, proposals, unresolved questions, rationale, and development coordination. Start with its [README](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/README.md) and [Established Design Decisions](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md).

Design and governance decisions belong in the Development repository. Approved framework artifacts belong here: the core, modules, knowledge resources, skills, workflows, agent adapters, specifications, templates, manifests, and validation assets.

If implementation content conflicts with an established design decision, do not silently choose an interpretation. Identify the discrepancy, follow the owner's latest explicit decision, and reconcile the design record and implementation deliberately. Periodically compare this repository's architecture documents and artifacts with the Development repository's approved decisions, especially after meaningful design milestones or structural changes. Report discrepancies and distinguish stale documentation from actual implementation defects. Do not assume any other repository is part of this project unless the owner explicitly introduces it.

## Design principles

- **Clear authority hierarchy:** core governance and standards constrain modules, workflows, adapters, and consuming-project configuration.
- **Core and extensions are separate:** the core must not depend on optional modules or agent platforms; modules depend on the core.
- **Agent independence:** Claude Code is the initial development environment, while portability to Codex and other agents remains foundational.
- **Semantic Versioning:** framework evolution follows MAJOR.MINOR.PATCH, with compatibility contracts defined before release.
- **Practical rigor and simplicity:** require evidence, traceability, appropriate verification, and continuity, while using the simplest practical controls that meet actual requirements and risks.
- **Standards alignment without indiscriminate adoption:** the approved method is Option B — a traceable requirements crosswalk with selective assimilation. Adopt only relevant requirements, preserve the four-responsibility Core boundary, place specialized requirements in appropriate extensions, and respect licensing. No named standard, control, technology, or certification requirement is adopted merely by reference.
- **Policy boundaries:** applicable mandatory external requirements, Framework Core/non-negotiables, framework governance, and mandatory organization/project restrictions take precedence over future user-level configuration, task instructions, and agent discretion. User-level configuration is not part of the initial active configuration stack and cannot weaken higher-level restrictions. The framework distinguishes named rule-protection classes from one four-level operational-risk scale and supports both multi-person governance and Single-Owner Mode for genuinely solo-owned projects.
- **Consumer boundaries:** project-specific configuration and operational state belong to consuming projects, not inside this repository when included as a Git submodule.

## License

This repository is licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE) and the [Apache-2.0 license text](https://www.apache.org/licenses/LICENSE-2.0).

## Architectural baseline

The initial [`FRAMEWORK.md`](FRAMEWORK.md) defines the framework's purpose, scope, conceptual model, authority hierarchy, core and extension boundaries, consuming-project boundary, versioning direction, and continuity expectations. It is an initial architectural definition; detailed specifications remain to be written and reviewed.

## Project status

This repository is the implementation home; the design record describes the approved direction and remaining open decisions. Do not infer that a proposed directory layout, module, skill, workflow, or specification exists until it is actually present and verified.

Before making substantial changes, read the design record and preserve the distinction between established decisions, recommendations, and unresolved questions. Keep implementation changes small, purposeful, and consistent with the core authority and compatibility contracts.
