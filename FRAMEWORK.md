# Framework Definition

**Status:** Initial architectural definition  
**Applies to:** Agentic Engineering Framework  
**Design authority:** [Agentic-Framework-Development](https://github.com/delaostia121/Agentic-Framework-Development), especially its [Established Design Decisions](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md).

This document defines the purpose, scope, conceptual model, boundaries, and high-level architecture of the Agentic Engineering Framework. It is an architectural baseline, not a complete implementation specification. Detailed contracts, schemas, validation rules, and operational procedures will be defined in dedicated specifications.

If this document conflicts with a more recent explicit decision by the project owner, the newer decision takes precedence. The discrepancy must be surfaced and the relevant records reconciled; agents must not silently choose an interpretation.

## 1. Purpose

The Agentic Engineering Framework is a reusable, agent-independent system for governing and supporting AI-assisted software engineering across multiple projects.

It provides a common engineering foundation that an AI agent can follow regardless of the agent platform being used. It is intended to make engineering work more consistent, traceable, verifiable, maintainable, and transferable between agents and sessions without forcing every project to use the same architecture or development methodology.

The framework is intended to provide:

- Governance and operating rules that define how agents conduct engineering work.
- Shared engineering standards, terminology, and contracts.
- Reusable engineering knowledge explaining concepts, principles, and trade-offs.
- Skills that guide agents through specific engineering tasks.
- Workflows that coordinate skills and activities across a development process.
- Agent adapters that expose framework capabilities through platform-specific mechanisms.
- Specifications, templates, manifests, and validation mechanisms that make framework behavior explicit and testable.

Claude Code is the initial development environment. Portability to Codex and other agent platforms is a foundational requirement, not a later redesign objective.

## 2. Scope and non-goals

### In scope

The framework governs and supports the engineering process around software projects. Its scope includes:

- Agent authority, responsibilities, and conflict resolution.
- Engineering quality and verification expectations.
- Requirements, specifications, traceability, and implementation planning.
- Reusable design and architecture knowledge.
- Task-oriented skills and coordinated workflows.
- Agent-platform integration and capability discovery.
- Versioning, compatibility, extension, and distribution contracts.
- Progress tracking, continuity, and handoff practices.

### Out of scope

The framework is not:

- A software product or application runtime.
- A replacement for the consuming project's own requirements, architecture, or technical decisions.
- A mandate to use one programming language, technology stack, architecture, or methodology.
- A requirement to apply every available engineering practice to every task.
- A platform-specific prompt collection tied exclusively to Claude Code or another agent.
- A repository for the consuming project's source code, project state, or project-specific documentation.

The first consuming project may be used to validate the framework, but its particular requirements and architectural choices must not become universal framework rules merely because it is the first consumer.

## 3. Foundational principles

1. **Clear authority:** agents and framework components operate under an explicit hierarchy.
2. **Separation of concerns:** the stable core is separated from optional capabilities and platform-specific integrations.
3. **Modularity:** capabilities are independently understandable and, where practical, independently selectable or installable.
4. **Portability:** canonical rules and capabilities do not depend on one agent platform.
5. **Controlled evolution:** changes are versioned, compatibility is explicit, and migrations are deliberate.
6. **Project independence:** consuming projects own their context, requirements, decisions, configuration, and operational state.
7. **Simplicity and proportionality:** use the simplest practical mechanisms that meet actual requirements and risks; add complexity only when justified, and avoid unnecessary bureaucracy, duplicated controls, premature abstractions, speculative implementation, and disproportionate maintenance burden.
8. **Extensibility:** modules, profiles, adapters, and future variations can evolve around stable core contracts.
9. **Traceability and continuity:** important requirements and decisions connect to implementation, verification, progress, and handoffs.
10. **Evidence-based reporting:** agents distinguish verified facts from assumptions and never claim unperformed or unsuccessful verification as successful.

Simplicity and proportionality apply across the framework as a cross-cutting engineering principle; they do not add another responsibility to Framework Core. Use the simplest practical mechanism that adequately satisfies demonstrated requirements and risks. Increase complexity only when concrete risks, requirements, or observed limitations justify it. Do not use simplicity as a reason to weaken essential security or mandatory protections. Keep designs usable for people with limited infrastructure or agent capabilities.

A lightweight design aid is to ask: (1) What actual problem does this solve? (2) Is it necessary now? (3) Is there a simpler solution? (4) What maintenance burden does it introduce? (5) What evidence would justify expanding it later? These questions guide design and implementation reviews; they are not a mandatory form or approval gate for every change.

## 4. Conceptual model

The framework separates the following concepts:

| Concept | Responsibility |
|---|---|
| Core | Stable governance, mandatory requirements, shared contracts, and extension rules |
| Standards | Common engineering expectations, terminology, interfaces, and quality criteria |
| Knowledge | Explains engineering concepts, principles, reasoning, and trade-offs |
| Skills | Teaches an agent how to perform a defined task |
| Workflows | Coordinates skills and activities across a larger process |
| Modules | Packages optional or specialized engineering capabilities |
| Profiles | Selects and configures a set of capabilities for an operating style or project need |
| Adapters | Exposes canonical framework behavior through an agent platform's supported mechanisms |
| Consuming-project configuration | Supplies project-specific context, requirements, constraints, and decisions |

These concepts are related but not interchangeable. In particular, a skill is not itself a governance authority, a workflow does not override the core, and an adapter translates framework behavior rather than defining a competing policy.

## 5. Framework component relationships and instruction precedence

### Framework component relationships

The following categories describe the framework's architecture; they are not, by themselves, the full instruction-precedence chain:

1. **Framework Core Constitution** — fundamental governance, mandatory agent operating rules, safety, evidence, verification, authority, and conflict-resolution requirements.
2. **Core Engineering Standards** — shared terminology, interfaces, quality requirements, conventions, and compatibility contracts.
3. **Modules and Engineering Practices** — optional or specialized capabilities such as Clean Architecture, DDD, SOLID, TDD, testing, refactoring, and their associated skills and workflows.
4. **Agent Adapters** — platform-specific translations and integrations for Claude Code, Codex, and other environments. Adapters have no independent policy authority.
5. **Consuming Project Configuration** — project requirements, architecture decisions, constraints, and additional project instructions.

### Instruction and policy precedence — agreed high-level direction

1. Applicable mandatory external requirements, including binding legal, platform, and execution-environment restrictions.
2. Framework Core and non-negotiable protections.
3. Framework governance policies.
4. Mandatory organization or consuming-project restrictions.
5. Future user-level configuration, limited to settings expressly designated user-configurable or conditionally configurable.
6. Immediate user task instructions.
7. Agent discretion.

Lower-authority layers may strengthen restrictions but cannot weaken, disable, or reinterpret inherited higher-authority requirements. User-level configuration is a future extension, not an active initial configuration layer; it cannot change Core/non-negotiables or weaken mandatory organization/project restrictions. Any controlled exception must be for a restriction designated exception-eligible and approved by the authority responsible for that restriction. User approval does not make a Core-prohibited operation permissible.

Higher precedence does not by itself authorize execution. Every operation remains subject to task authorization, permission boundaries, operational risk, and execution controls.

### Rule protection classes and operational risk

The framework uses two separate classification axes:

- **Rule protection class:** Absolute; Exception-controlled; or Configurable. These are named categories that determine whether a rule is runtime-non-overridable, eligible for a narrowly scoped exception, or adjustable within authority boundaries. They are not numbered risk levels.
- **Operational risk:** Level 1 — Low; Level 2 — Moderate; Level 3 — High; or Level 4 — Critical. This determines operational scrutiny and exception-approval requirements.

The approved six operational-risk dimensions are capability, privilege, impact, reversibility, exposure, and failure potential. Scope is assessed within impact and exposure, not as a seventh dimension. Apply the highest applicable level and mandatory escalation triggers; projects may raise but not lower framework-mandated minimums. Uncertainty must be surfaced and resolved or treated at the higher plausible level. Risk classification does not grant permission.

### Controlled exceptions and governance modes

A controlled exception is possible only for a rule explicitly designated exception-eligible and only with approval by the authority that owns that restriction. It must be narrow, justified, risk-disclosed, time-limited or completion-bound, auditable, and revocable. It cannot violate Framework Core, non-negotiable protections, or applicable mandatory external requirements. The retired three-tier exception assessment is not a separate scale; its useful safeguards are included proportionately in the shared exception request/review.

**Multi-person governance mode:** minimum human approvals are one authorized approver for Levels 1–2, two independent authorized approvers for Level 3, and three independent authorized approvers with unanimity for Level 4. The project owner may count as one approver when authorized and distinct from the requester. All approvers must be separately authenticated and must approve the same request. The requester cannot approve their own request in this mode. Material changes to the approved scope require renewed approval; there is no automatic reduction in approval count when someone is unavailable or declines. Where project governance reserves a final owner veto, the owner may reject an exception after the required approvals but cannot replace or reduce those approvals.

**Single-Owner Mode:** a genuinely solo-owned and controlled project may rely on its sole owner as the only human decision authority for exceptions to that project's own eligible restrictions at every operational risk level, including Levels 3 and 4. The owner may request and approve their own exception. This is not described as independent multi-person review. It is unavailable where co-owners, an organization, client, contract, or other higher-authority policy owns or governs the affected restriction. It cannot override Core/non-negotiables, mandatory external requirements, or another authority's restrictions; it does not lower risk, remove authentication, or waive mandatory execution controls. Material risks must be disclosed and acknowledged, and the decision must be recorded with rationale, scope, duration, safeguards, and recovery measures. Agents cannot approve or impersonate the owner. Single-Owner Mode may apply to the framework project itself if it genuinely meets the sole-ownership and governance criteria; it does not waive the formal, owner-approved framework amendment process, authorize runtime exceptions to Absolute protections, or displace already-delegated maintainer responsibilities and other established governance requirements. Reassess the mode if ownership or governance changes.

The earlier Normal/Sensitive/High-risk labels are not a separate ordinal risk scale. Baseline session authentication remains required; sensitive data or privileged access may require additional controls; Levels 3 and 4 require verified authentication before execution plus separate operation authorization. Data sensitivity remains a contextual control condition.

The Level 4 unanimous exception approval in multi-person governance mode is distinct from the majority-vote independent decision panel used for maintainer-misconduct determinations.




### Related approved governance and security baselines

This architectural definition summarizes the governing direction. The Development repository's [Established Design Decisions](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md) remains the detailed design record for the following approved requirements:

- **Actor identity, credentials, and delegation:** [configuration actor identity and delegation](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#configuration-actor-identity-and-delegation-agreed-2026-12-31), [hybrid credential management](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#hybrid-credential-management-agreed-2026-12-31), and [session credential renewal and risk-derived authorization](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#session-credential-renewal-and-risk-derived-authorization).
- **Configuration safety:** [restricted-setting overrides, schema-directed merge semantics, protected configuration history, and the B/C isolation boundary for audit records](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#configuration-and-customization).
- **Maintainer misconduct and independent review:** [investigation initiation](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#investigation-initiation-for-suspected-maintainer-misconduct-agreed-2027-01-01), [separation of investigation and final determination](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#separation-of-investigation-and-final-determination-agreed-2027-01-01), and [independent decision-panel safeguards](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#independent-decision-panel--quorum-and-anti-stalling-safeguards-2027-01-01).
- **Intellectual property:** [the Absolute protection separating IP ownership from governance authority](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#intellectual-property-protection-and-separation-from-governance-authority).
- **Third-party skill material:** [the approved per-skill provenance and THIRD-PARTY-NOTICES.md requirements](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#skill-metadata-and-third-party-provenance--2027-01-01).

These references preserve a single detailed decision record rather than duplicating the full governance procedures here. They describe approved design requirements; they do not imply that the related technical enforcement has already been implemented.

### International standards alignment and Core assimilation

The owner has approved Option B — a standards crosswalk with selective assimilation — as the methodology for assessing current international standards and related authoritative specifications for possible use in the framework. The objective is alignment through deliberate, traceable evaluation, not wholesale import or automatic adoption. Keep the Core within its four approved responsibilities and apply simplicity/proportionality. This approval authorizes detailed mapping but does not adopt any named standard, control, technology, or certification requirement and does not itself change Core. The Development repository's [approved standards-alignment method and initial candidate landscape](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/ESTABLISHED-DESIGN-DECISIONS.md#international-standards-alignment-and-core-assimilation--strategic-direction-and-option-b-methodology-approved-2027-01-01) records the workstream. The dedicated [Standards Candidate Register and Requirement Crosswalk](https://github.com/delaostia121/Agentic-Framework-Development/blob/main/docs/STANDARDS-REGISTER-AND-CROSSWALK.md) is the evidence record for source IDs, exact editions, authoritative citations, access/licensing, and provision-level mapping. Use precise clause or section references for every source-derived requirement; do not claim clause-level review from an abstract or catalogue entry. No named standard is adopted by this statement.

### Conflict-resolution principles

- Higher-authority requirements take precedence over lower-authority instructions.
- No skill, workflow, module, adapter, or agent can grant itself higher authority.
- An adapter must preserve the meaning and force of canonical framework requirements; it must not weaken or silently reinterpret them.
- A consuming project may add constraints and stronger requirements, but may not silently remove mandatory higher-level protections.
- Lower-authority configuration may add restrictions but cannot weaken inherited mandatory restrictions.
- Conflicts must be identified and surfaced rather than resolved through arbitrary interpretation.
- Material conflicts at the same authority level require clarification from the appropriate decision owner.
- Canonical authority rules must be defined centrally and referenced by other components rather than copied inconsistently.

The high-level precedence direction is agreed; detailed conflict, identity, exception-enforcement, and operational contracts remain to be specified.

## 6. Core and extension boundaries

### Core

The Core is the smallest stable foundation required by every conforming framework implementation. Its responsibilities are deliberately limited to four foundational areas:

1. **Authority:** define who or what may issue instructions and make decisions.
2. **Mandatory agent operating contracts:** define the behavior and interaction requirements every agent using the framework must follow.
3. **Safety and integrity:** establish protections that modules, skills, workflows, adapters, and project instructions cannot bypass.
4. **Extension contracts:** define how modules and adapters integrate without compromising Core authority or protections.

The Core must not absorb complete engineering methodologies, specialized practices, or project-specific workflows. Those belong in Engineering Standards, optional Modules and Practices, or other appropriate extensions. The Core must remain independent of optional modules and agent platforms. Core governance must remain usable even when no optional engineering module is installed.

### Modules

Modules package optional or specialized capabilities. Examples may include software design, architecture, testing, documentation engineering, and development practices.

Modules depend on core contracts; core must not depend on individual modules. Removing an optional module must not break core governance or unrelated capabilities. Independent selection and installation are desired, but the packaging and dependency mechanisms remain to be specified.

### Profiles

A profile selects and configures a collection of modules and practices for an operating style or project need. Potential examples include Minimal, General Software Engineering, Strict Architecture, and Experimental Development. These are examples, not finalized profiles.

A profile may impose stronger requirements than the core, but it cannot override mandatory core governance. The profile schema and composition rules remain open.

### Agent adapters

Adapters expose canonical framework capabilities through platform-compatible instruction files, skill discovery, commands, hooks, or other integration mechanisms. Claude Code is the first target; Codex and a generic adapter are anticipated.

The framework must not assume all platforms discover the same files or support the same features. Adapter-specific mechanisms must remain outside the platform-independent core, and adapters must preserve canonical semantics.

## 7. Knowledge, skills, and workflows

- **Knowledge** explains what a concept is, why it matters, when it applies, and its trade-offs.
- **Skills** provide an actionable procedure for an agent to perform a bounded task, including inputs, constraints, outputs, and verification.
- **Workflows** coordinate multiple activities or skills across a larger engineering process.

Skills use progressive disclosure: an agent loads an enabled, relevant skill and its references when needed rather than loading the entire library into context. The approved discovery direction combines automatic discovery with explicit central registration. Discovery recursively searches only beneath explicitly approved skill discovery roots for `skill.yaml` manifests; nested skill directories do not need separate discovery-root registration. The approved roots are declared through the framework-owned central configuration file at `config/framework.yaml`, rather than hardcoded into discovery logic or independently declared by modules. Project-specific discovery-root declarations are deferred from the initial design. Directories outside approved roots, including `registry/`, are not scanned unless separately approved as roots. Discovery identifies candidates only; validation, registration, project activation, and on-demand loading remain distinct stages. The registry references each skill's manifest rather than duplicating its content; profiles and consuming-project configuration determine skill availability, and enabled skills load on demand. The initial YAML organization for discovery settings is approved as `skills.discovery.roots` in `config/framework.yaml`. Root values are explicit framework-root-relative directory paths; discovery is recursive; the manifest filename is fixed as `skill.yaml`; absolute paths, paths escaping the framework root, and wildcard/glob roots are excluded initially; duplicate roots are rejected; missing/non-directory roots produce actionable errors; and symlinks must not be followed outside the authorized boundary. Invalid configuration must not trigger a full-repository fallback. Profiles and consuming-project configuration cannot add, expand, narrow, or disable discovery roots in the initial version; the approved roots are common to all profiles and consumers and are controlled only by central framework configuration. The literal root values, detailed JSON Schema constraints, canonical path/case handling, symlink enforcement, and exact error format remain to be specified. The suggested consuming-project configuration path `.agents/config/framework.yaml` is separate and remains unapproved.

**Skill sourcing direction:** The initial approach is hybrid and original-first. New skills should be authored internally by default. Existing repositories may be researched, and selected skills or portions may be imported or adapted only after **risk-based comprehensive evaluation**. Every candidate receives baseline evaluation, while deeper review scales with its complexity, capabilities, privileges, potential impact, and consequences of failure or malicious behavior. Relevant review dimensions include technical correctness and quality, security, framework compatibility and dependencies, maintainability, testability, provenance, and license/permission conditions. Thoroughness takes priority over computational cost; required checks must not be weakened merely to save resources. Automated checks alone do not authorize acceptance or registration, and unclear licensing or permission remains a stop condition. Bulk or automatic imports are not trusted by default, and external repositories should not be mandatory runtime dependencies. Third-party material must follow the approved per-skill `THIRD-PARTY-NOTICES.md` requirements. The long-term direction is to keep a transition toward fully first-party, internally authored skills in view; no immediate migration date or automatic replacement is implied.

The approved minimal YAML registry schema is:

```yaml
schema_version: "1.0"

skills:
  java-unit-testing:
    manifest: "skills/java/testing/skill.yaml"
    status: "active"
  clean-architecture:
    manifest: "skills/architecture/clean-architecture/skill.yaml"
    status: "deprecated"
```

Both entries are illustrative examples, not approved directory layouts or actual registered skills. They demonstrate the active and deprecated lifecycle values. The `skills` mapping is keyed by skill ID; each entry contains only a manifest path relative to the framework root and a lifecycle status. The initial statuses are `active` and `deprecated`. Presence in the registry means registered, and the mapping key must match the referenced manifest's `id`. Registry validation checks the supported schema version, unique IDs including duplicate YAML mapping keys, manifest resolution, ID agreement, recognized status, and discovery/registry reconciliation.

The registry does not duplicate manifest metadata or control project activation. The schema is approved as a design contract, but no executable registry file or runtime behavior is implemented by this document. The registry file location is approved as `registry/skills.yaml` in a dedicated directory at the framework root. Recursive discovery within explicitly approved roots is also approved; the exact root paths and complete skill-folder taxonomy remain open. The registration workflow, registry maintenance and refresh/removal behavior, deprecation consequences, controlled tag vocabulary, and adapter mechanics remain to be specified separately.



### Central skill registry location

The approved registry path is `registry/skills.yaml`, in a dedicated `registry/` directory at the framework root. This separates the central inventory from skill content and skill discovery directories. Registry manifest references are relative to the framework root.

The hybrid skill organization remains in effect: tags provide multi-dimensional classification, folders provide physical organization, modules group related capabilities, profiles/project configuration determine availability, and enabled skills load on demand. Discovery recursively searches beneath explicitly approved skill roots; nested skill directories do not need separate root registration. The exact root paths, full skill-folder taxonomy, and controlled tag vocabulary remain to be specified.

This path decision does not create the registry file or implement discovery/loading behavior.

### Central framework configuration location

The approved location for framework-owned central configuration is `config/framework.yaml` at the framework repository root. This is the central source for approved framework skill discovery roots and is distinct from the consuming project's own configuration, which remains outside the framework submodule. The suggested consuming-project path `.agents/config/framework.yaml` remains a recommendation, not an approved path contract.

This decision establishes the framework-owned file location only. The file has not been created. Its YAML key/schema, JSON Schema, concrete discovery-root values, path validation rules, and interaction with framework defaults → selected profile → consuming-project configuration remain to be specified.

### Initial skill-discovery configuration design

The owner approved the initial configuration organization as:

```yaml
schema_version: "1.0"

skills:
  discovery:
    roots:
      - "skills"
```

The key structure `skills.discovery.roots` is approved; the example path `skills` is illustrative and is not an approved concrete discovery root. The approved path guardrails and remaining open details are recorded in the Development repository's Established Design Decisions. In particular, no concrete discovery root, full skill-folder taxonomy, complete JSON Schema, or runtime behavior is created by this architectural document.

### Risk classification for externally sourced skills and operations

The framework uses one four-level operational-risk classification, separate from the named rule-protection classes (Absolute, Exception-controlled, Configurable):

- **Level 1 — Low:** explanatory, reference, or documentation guidance; limited consequences, low exposure, and generally reversible effects.
- **Level 2 — Moderate:** engineering guidance or normally reviewable/reversible changes with bounded and manageable consequences.
- **Level 3 — High:** operations materially affecting projects, environments, data, permissions, or security.
- **Level 4 — Critical:** potentially severe, widespread, difficult-to-reverse, or security-sensitive operations.

Classification considers six dimensions: **capability**, **privilege**, **impact**, **reversibility**, **exposure**, and **failure potential**. Scope is considered within impact and exposure, not as a seventh dimension. The highest applicable risk and mandatory escalation trigger govern. Insufficient evidence temporarily raises the assessment to the higher plausible level until uncertainty is resolved; notify the user before an uncertain operation proceeds. Record an evidence-based rationale and reassess after material changes.

Risk classification determines review scrutiny and applicable controls; it does not authorize execution. Every level retains baseline evaluation and provenance, licensing, compatibility, validation, and registration requirements. Weighted risk scoring is excluded from the initial standard because it can dilute severe risks, create false precision, and be manipulated.


### Initial mandatory skill-risk escalation triggers — approved 2027-01-01

The initial standard classifies skills using concrete criteria and examples plus mandatory escalation triggers. Weighted risk scoring is not part of the initial standard. Any future scoring proposal requires separate review and must never override a mandatory escalation trigger.

**Mandatory Trigger 1 — Credential and secret access:** actual capabilities to access, retrieve, manage, or transmit credentials/authentication secrets require at least Level 3 — High. Broad administrative privileges, production-critical secrets, cross-system credentials, or deliberate unauthorized acquisition require Level 4 — Critical. Explanatory material alone does not automatically trigger escalation.

**Mandatory Trigger 2 — Destructive or irreversible operations:** capabilities enabling or directing significant destructive operations require at least Level 3 — High. Production-system or critical-data destruction, multi-system impact, or lack of reliable recovery requires Level 4 — Critical. Explanatory material alone does not automatically trigger escalation.

**Mandatory Trigger 3 — Arbitrary code and command execution:** execution capabilities that can materially affect a project or environment require at least Level 3 — High. Unrestricted or broadly privileged execution, system-wide/administrative control, remote execution across multiple machines, or capability to compromise critical infrastructure requires Level 4 — Critical. Bounded execution in a controlled project environment remains Level 3 and does not automatically become Level 4; ordinary terminal use alone does not automatically trigger Level 4. Explanatory material that does not enable or direct execution is classified according to its actual capabilities and other applicable criteria.

**Trigger 3 execution safeguards:** initial controlled execution combines an explicitly authorized environment with task-limited permissions. A pre-execution declaration must identify the environment and its type, accessible resources, permissions, external connectivity, enforcement mechanisms, verification status, and known limitations. Manual declarations are allowed when automation is unavailable, but agents cannot self-certify their claims as independently verified. Material environment/permission/resource/enforcement changes require revalidation before affected execution continues, and periodic revalidation is also required. If controls are insufficient, deny high-risk operations that require missing or unverified controls; lower-risk work may proceed only when explicitly bounded, its limitations and risks are disclosed, and residual risk is acceptable. Initial-operation authorization is the current model: reasonably related subsequent operations may be covered, but material changes in risk, capability, resources, data exposure, external interaction, destructive potential, persistence, or consequences require reassessment and, where necessary, renewed authorization. Explicit execution-scope authorization remains a future direction. User approval cannot override the Core or non-negotiable restrictions.



**Mandatory Trigger 4 — Sensitive data access and disclosure:** capabilities enabling access to, processing of, or transmission of sensitive information in a way that materially exposes protected data require at least Level 3 — High. Bulk extraction, unauthorized disclosure, exposure of highly sensitive or regulated information, or transmission capable of causing widespread or severe harm requires Level 4 — Critical. Bounded authorized access with defined data-handling restrictions is Level 3 and does not automatically become Level 4. Explanatory material that does not enable sensitive-data access or disclosure is classified according to its actual capabilities and other applicable criteria.

**Trigger 4 data safeguards:** apply task-scoped minimum access (only the narrowest practical access necessary for the authorized task; prefer specific resources and read-only permissions), purpose-limited processing (use information only for the authorized purpose), and disclosure limitation (do not expose or transmit information beyond authorized recipients, destination, purpose, and scope). External transmission remains subject to Trigger 5's default-deny safeguard. Broader access requires justification and appropriate authorization.


These are mandatory minimum classifications; the highest applicable risk classification governs. Classification determines review scrutiny and does not itself grant execution authorization.


**Mandatory Trigger 5 — Network communication and external system interaction:** network activity that can materially expose data, modify external systems, or perform remote operations requires at least Level 3 — High. Broad or privileged remote access, potential bulk data exfiltration, sensitive data sent to untrusted endpoints, or remote operations capable of compromising critical infrastructure or multiple systems requires Level 4 — Critical. Retrieving publicly available information from a trusted source does not automatically trigger Level 3.

**Associated execution safeguard:** External communication is denied by default unless its destination, purpose, data exposure, and authorization have been established. This safeguard is separate from classification; exact enforcement and authorization mechanisms remain to be specified.


**Mandatory Trigger 6 — Privilege escalation and permission boundary violations:** capabilities enabling direct or indirect attempts to obtain or exercise permissions beyond task authorization require at least Level 3 — High. This includes escalation through another agent, tool, workflow, plugin, adapter, or chained operation. Compromise of root/administrator-equivalent authority, central framework authorization, persistent unauthorized privileged access, multiple security boundaries, or critical infrastructure requires Level 4 — Critical. An attempted bypass is not automatically Level 4; classification reflects actual capability and potential consequences.

**Delegation safeguards:** delegation is permitted only where authorized responsibilities overlap and the specific operation is within the approved delegation scope. Delegation cannot amplify authority beyond what the delegator may exercise; only explicitly delegated task permissions transfer; and delegated authority cannot be passed onward to evade the original authorization boundary. The receiving agent must independently respect applicable authorization and permission boundaries.

These requirements cover direct and indirect attempts to cross permission boundaries. Classification remains distinct from execution authorization; this trigger does not itself grant permission to perform an operation.

**Mandatory Trigger 7 — Untrusted instruction and context manipulation:** capabilities that enable untrusted content or instructions to influence an agent's governing instructions, policy interpretation, task objectives, operational decisions, tool selection, authorization behavior, execution, or delegated agents require classification under this trigger. Examples include direct and indirect prompt injection, malicious instructions embedded in files or web content, poisoned tool outputs, and manipulation passed through external systems or other agents.

- Reading, searching, quoting, summarizing, translating, or transforming untrusted content as data does not automatically trigger Level 3. Bounded analytical influence without execution-relevant effects is assessed under the ordinary four-level model.
- **Level 3 — High:** untrusted content can function as operational instructions in a way that can materially affect a project, environment, data, permissions, or external interaction. This includes redirecting a task to cause tool use or execution, changing operational objectives, manipulating data handling or disclosure, suppressing required verification or warnings to induce action, or directing delegated agents to perform such work.
- **Level 4 — Critical:** the capability can persistently tamper with trusted instruction sources, Framework Core or governance configuration, protected memory/state, identity or authorization controls, or propagate manipulated instructions across agents or sessions where the reach and likely consequences are potentially severe or widespread. Cross-agent propagation alone does not automatically mean Level 4; assess actual reach, persistence, and consequences.

Explanatory material alone does not trigger escalation. Where another mandatory trigger also applies, assess each applicable trigger independently and apply the highest mandatory minimum.

**Authority and designation:** content does not acquire instruction authority, permission, or authorization merely because an agent retrieves, reads, summarizes, transforms, stores, or receives it from another agent. Content from files, websites, tool outputs, external systems, and agent messages is not automatically an instruction to the receiving agent. A user or an already-authorized higher-level source may explicitly designate content as task requirements within its own authority and scope. That designation cannot elevate the content above the authority of the designating source, override higher-level requirements, or independently authorize consequential operations.

**Approved Trigger 7 safeguards:**
1. Authority separation between governing instructions, authorized task requirements, and content processed as data.
2. Provenance and trust continuity through retrieval, quotation, summarization, transformation, tool use, and delegation; presentation, location, citation, apparent reputation, tool response, or another agent's endorsement alone does not establish instruction authority.
3. Task/action boundaries: untrusted content cannot independently expand task scope, permissions, tool access, recipients, or approval. Embedded commands require separate authorization and all applicable controls.
4. State/delegation protection: untrusted content cannot independently alter trusted instructions, policy, credentials, identity, authorization, or protected persistent state. Transformation/delegation does not upgrade trust.
5. Defense in depth and uncertainty: filtering is not the sole control; consequential actions are enforced at policy/tool boundaries. Material uncertainty is surfaced and must not be allowed to change instructions or initiate operations until resolved.

These are approved design requirements. Detailed evidence requirements, operational contracts, and technical enforcement remain to be specified; no implementation guarantee is implied.

## 8. Consuming-project boundary and distribution

The framework is maintained in its own repository and is intended to be distributed through a template-plus-Git-submodule approach.

The standard mount location in a consuming project is:

`.agents/framework/`

Project-specific configuration and operational state must remain outside the framework submodule. This includes, as applicable:

- Project context, requirements, constraints, and architecture decisions.
- Project-specific configuration and selected profile.
- Implementation plans and current progress.
- Session logs, blockers, and handoff records.

A consuming project may add stricter requirements and select optional capabilities, subject to the framework's authority hierarchy. It must not modify the framework submodule as a substitute for recording project-specific configuration.

## 9. Versioning and compatibility

The framework follows Semantic Versioning:

`MAJOR.MINOR.PATCH`

- **MAJOR** indicates breaking changes to core contracts, governance, or compatibility expectations.
- **MINOR** indicates backward-compatible functionality or capability additions.
- **PATCH** indicates backward-compatible corrections that do not change public interfaces or expected behavior.

Framework, module, and adapter compatibility must be explicit. Modules may declare supported framework version ranges. Exact manifest schemas, compatibility semantics, deprecation rules, and migration procedures will be defined in a dedicated specification.

## 10. Engineering process and continuity

The intended engineering lifecycle is:

1. Define or clarify the project and task requirements.
2. Produce or update the relevant technical specification.
3. Plan the implementation and verification.
4. Implement the change.
5. Verify the result against requirements and applicable standards.
6. Record the outcome and hand off remaining work where necessary.

Work status should reflect actual evidence. Implementation is not complete merely because code has been written. Failed verification returns work to an active state; blockers and limitations must remain visible.

Documentation is maintained alongside implementation. After each meaningful development task or milestone, update relevant specifications and progress records. Record approved design changes, material assumptions, blockers, changed artifacts, and verification results. Keep handoff information current enough for another agent or session to resume. Do not mark work complete unless implementation and verification support that status.

## 11. Specifications to follow

This definition establishes the architectural baseline. It is expected to be expanded through dedicated specifications, including:

- Core constitution and authority/conflict resolution.
- Core mandatory operating requirements.
- Core/module boundary and extension contracts.
- Knowledge, skill, and workflow contracts.
- Module and profile manifests and dependency rules.
- Agent adapter requirements and conformance.
- SemVer, compatibility, deprecation, and migration.
- Validation and conformance testing.
- Continuity, progress tracking, and handoff.

These specificatio