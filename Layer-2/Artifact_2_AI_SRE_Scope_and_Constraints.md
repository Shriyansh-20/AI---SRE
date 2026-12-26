# Artifact 2 — Scope and Constraints Document

**AI SRE | Layer 2 | Version 1.0 | 26 December 2026**

Status: Consolidated for team review and sign-off. Built from Artifact 1 and both Layer 2 discussions. The follow-up supersedes earlier choices where the team explicitly revised them. Provisional choices, unresolved limits and conflicts are identified rather than silently finalized.

## Executive summary

The MVP will serve one organization and investigate deployed, cloud-hosted production applications. It will use existing model APIs, a CLI and HTTP API, and a simple single-service deployment rather than Kubernetes or an independently deployed microservice architecture. Its principal demonstration is the Layer 1 reference incident: a Python web application returns HTTP 500 errors after a deployed configuration change. The system must investigate, prepare and test a repair in isolation, obtain human approval, observe production outcomes and preserve the incident record. Initial validation uses synthetic fixtures; sanitized historical and real incidents follow subject to authorization. The team discussed two or three independent concurrent sessions as a provisional demonstration target. Cost and runtime ceilings remain unmeasured.

## 2.1 Supported environments
Questions: Q2.1, Q2.3, Q2.4, Q2.5, Q2.6, Q2.13.

| Dimension | MVP boundary | Future / unresolved |
| --- | --- | --- |
| Organization | One organization; separate context for incidents and authorized teams. | Multi-organization and shared multi-tenant operation deferred; dedicated deployments considered. |
| Platform hosting | Simple cloud deployment; no owned GPU or on-premises infrastructure required. | Dedicated/private hosting is a future option, not a validated MVP requirement. |
| Target applications | Deployed cloud-hosted production applications, not local or staging-only failures. | Private infrastructure and additional environments deferred. |
| Cross-team investigation | Permitted within the organization only where relevant evidence and tools are authorized. | Cross-team approval and access policies need validation. |
| Integrations | Existing monitoring, repository and deployment-history systems; multiple sources can be used. | Specific connectors, interface contracts and integration coverage remain open. |

The team prefers separate deployments for independent organizations in future. That preference does not establish a guarantee of isolation: credentials, persistent records, model-provider interactions and execution context also require protection. For the MVP, single-organization scope removes the need to demonstrate shared multi-tenant hosting but not incident-level or team-level access controls.

## 2.2 Supported application types
Questions: Q2.2, Q2.6, Q2.7, Q2.14, Q2.22.

**Target:** live production failures after deployment; the reference scenario is a configuration-induced HTTP 500 failure in a Python web application. Deployment history is evidence, not an expansion into a general failed-CI repair product.

The team intends to accommodate common applications: Python (Django, FastAPI), Java (Spring Boot), JavaScript/TypeScript (including React and Next.js), and C++. These are candidate support targets, not a verified compatibility matrix. Python is the concrete reference-case baseline. Understanding a language through an LLM is insufficient to demonstrate end-to-end repair support; each claimed support target must be reproducible, executable and testable in isolation. Platform implementation languages are a separate decision.

### Development and validation data

- Begin with controlled synthetic incident fixtures with a known failure and expected outcome. The reference configuration failure is the starting demonstration.
- Progress to sanitized historical incidents and then authorized real incident data after evaluating capability and obtaining necessary access/permissions.
- Validate diagnosis and repair against observable evidence, reproducible tests and human review; approval alone does not prove production recovery.
- Attempt to reproduce relevant application code, configuration, runtime conditions and dependencies in an isolated environment. The team expects code replication to help but has not established that code alone is sufficient.
- If a failure cannot be reproduced, record the gap and do not claim a verified repair. The exact fallback and reproducibility criteria remain open under Artifact 1's safe-handoff boundary.

## 2.3 Deployment boundaries
Questions: Q2.4–Q2.6, Q2.8–Q2.10, Q2.13, Q2.14, Q2.18, Q2.19, Q2.22.

### Permissions and human authority

| Resource or action | Boundary |
| --- | --- |
| Production telemetry and monitoring | Authorized read access to logs, metrics and traces; no modification of monitoring or log systems. |
| Source and deployment history | Authorized read access to repositories, commits, changes, pipeline records and runtime/deployment context as available; no requirement for intelligent owner discovery. |
| Production databases and services | No direct production database access or write access to live services as established in initial discussion. |
| Repair code and tests | Write only in an isolated working copy/dedicated non-protected branch; present a PR or equivalent reviewable change. |
| Main and production branches | No direct agent writes or bypass of protected-branch review; authorized humans control merge and deployment. |
| Investigation progress | Engineers can inspect checkpoints, evidence and results, and provide optional input. Preserve initial human priority validation and mandatory final review. |
| Post-deployment outcome | Observe production behaviour using authorized read access; record recovery, failed deployments and regressions. |

A disposable testing environment must not affect live production. Branch isolation alone does not establish runtime isolation; access to production credentials, services, data and network destinations must be bounded. The exact enforcement mechanism, environment lifecycle and reproduction fidelity remain design dependencies. Preserve evidence, hypotheses, relevant actions, changes, test results, review decisions and outcomes after environment destruction; retention and sensitive-data handling remain open.

### Deployment and user interface

| Decision | Rationale and status |
| --- | --- |
| CLI and HTTP API | Agreed for initial operation. Must support evidence inspection, optional feedback, approval/rejection and outcome visibility. A sophisticated GUI is not required. |
| Simple cloud deployment | Agreed revision: Kubernetes is not required at present. Reassess if measured operational requirements justify orchestration. |
| Single deployable service initially | Earlier agreement retained. Independent services, message queues and extra databases are future options dependent on measured bottlenecks and workload. |
| Persistence | Preserve incident records and execution history. No final storage technology or multi-database synchronization requirement is established. |

### Explicit conflict with Artifact 1

In the latest dependency-failure discussion (follow-up lines 481–487), the suggestion that changes can be pushed when reviewers are unavailable conflicts with mandatory human approval if “push” means merge or production deployment. The same discussion later reaffirms human PR review (lines 513–519). This artifact retains Artifact 1: proposing work in an authorized isolated branch may be possible, but no production merge/deployment or approval bypass is permitted without an authorized reviewer. If the team intends to change that requirement, it must explicitly revise Artifact 1 and reassess safety. This is an editorial resolution pending confirmation, not a new team decision.

## 2.4 Budget constraints
Questions: Q2.9–Q2.12, Q2.15–Q2.18.

The worksheet allows six months and a limited initial budget. The team wants to minimize expenditure while it has no product revenue. No currency amount or approved monthly cost ceiling was provided. Record actual spending and use measured incident workload and performance before committing numeric limits.

| Constraint | Current position | Validation / outstanding limit |
| --- | --- | --- |
| Monthly infrastructure spend | Minimal, simple hosting; avoid premature orchestration and owned GPU resources. | Total monthly cap and included categories TBD (hosting, storage, sandbox, network, model usage). |
| Model expenditure per incident | Measure calls, input/output usage and cost; send relevant context rather than unnecessary full history. | Acceptable per-incident cap by priority and value TBD. |
| Priority | Higher-priority incidents may receive more resources and faster handling. | Human-defined priority policy, budget tiers and escalation authority TBD. |
| Concurrency | Two or three independent simultaneous incidents proposed for MVP demonstration; context must not cross sessions. | Provisional target, not tested capacity. Benchmark simultaneous investigations and sandbox runs; overload behaviour TBD. |
| Investigation duration | Must terminate; earlier discussion proposed two or three unsuccessful iterations before escalation. | Provisional retry example only; wall-clock, expenditure, progress and iteration limits TBD. |
| Limit reached | Inform engineer; request more resources or explicit continuation/new session. | Authorization, cumulative cost accounting, state continuity and maximum extension policy TBD. |

The limit must not be silently reset by creating another session. This is a constraint to confirm, derived from the team's bounded-execution requirement. A safe handoff should preserve findings, uncertainty and consumption to date. Numeric performance and budget thresholds are not claimed to be validated.

## 2.5 Provider assumptions
Questions: Q2.11, Q2.12, Q2.13, Q2.16, Q2.19, Q2.22.

### Model use and control

- Use existing external LLM APIs in the MVP; no training from scratch, fine-tuning or owned GPU infrastructure. No model/provider is formally selected.
- Future fine-tuning may address measured diagnostic/repair performance or specialized needs. GPU investment may be reconsidered when request volume and API spend justify evaluation of total operating cost, capability and control.
- External processing of organizational evidence is conditional on authorization and applicable data-handling restrictions. The team requires that submitted customer code/evidence not be used for provider training; verify provider terms, settings, retention and processing boundaries before use. Incident urgency alone does not authorize disclosure.
- The original discussion proposed fallback providers. Follow-up recognizes model switching can lose context, affect accuracy and increase cost. Privacy equivalence is also unverified. Provider flexibility is a goal, not proof of interchangeability.

### Dependency-failure behaviour

| Dependency unavailable | Resulting limit and expected behaviour |
| --- | --- |
| Primary LLM | New model-dependent investigation/repair may stall. Preserve evidence/status, notify engineer and use only an authorized, evaluated fallback if available. |
| All approved models | No claim of AI diagnosis or repair; report unavailability and hand off. Non-model background work may continue if available; exact resume mechanism open. |
| Logs, metrics, traces or repository | Report unavailable sources and partial findings; continue only evidence-supported activities. No blind modifications. |
| Sandbox/test environment | Cannot claim validated repair; preserve work, report blockage and seek human assistance. |
| Human reviewer | Wait or escalate under organizational policy; no protected-branch merge or deployment bypass. |
| Persistence or capacity | Reliable state/history or timely execution may be impaired. Report limitation; recovery, admission and resume policies TBD. |

The team expressed that most dependencies are essential. Not every dependency failure makes every product responsibility impossible; the table preserves safe Layer 1 behaviour while defining fallback details as unresolved. The table is a synthesis, not an implementation design.

## 2.6 Explicit non-goals
Questions: Q2.1–Q2.3, Q2.7–Q2.14, Q2.15, Q2.19.

- Shared multi-tenant operation, multi-organization rollout and private/on-premises support in the initial MVP.
- General-purpose coding, feature development, fixing local/staging-only failures or arbitrary CI failures, and unrestricted cross-team access.
- Automatic production deployment, protected-branch writes, bypassing human review, direct production mutation or direct production database access.
- Sophisticated GUI/dashboard; replace existing monitoring platforms; automated ownership discovery or intelligent reassignment.
- Kubernetes, independently deployed microservices, queues or extra database technologies as mandatory MVP infrastructure before a measured need exists.
- Training a custom model from scratch, fine-tuning or owning GPU infrastructure for the MVP.
- Guaranteed resolution of every incident, support for every language/framework, unlimited investigation or unvalidated provider equivalence.
- Unapproved use of sensitive production data or cross-organization context.

## 2.7 Unresolved dependencies
Questions: Q2.1–Q2.23, especially Q2.15–Q2.23.

### Fixed requirements versus revisable decisions

| Classification | Example |
| --- | --- |
| Fixed inherited requirement | Investigate production failures, preserve traceable evidence, test repairs outside production, require human authorization and record production outcomes. |
| Constraint | Single-organization MVP, limited resources and initial cloud-target scope; comply with data access and disclosure boundaries. |
| Revisable decision | CLI/API, simple deployment, external models and synthetic-first validation. Rationale: narrow scope and limited workload/budget. |
| Provisional assumption | Relevant evidence is accessible; existing models and isolated environments are adequate; human reviewers can be reached. |
| Unknown | Actual costs, supported language coverage, concurrency, verification criteria and provider policies. |

PostgreSQL is the worksheet's example of a decision that depends on data volume; it is not a finalized storage choice. Record the rationale and expected data volume/access patterns separately from any selection; measure actual workload and revisit if assumptions fail. Record engineering design decisions separately from incident memory, including unresolved or disproven assumptions rather than deleting them.

### Provisional assumption and dependency register

Each item is explicitly provisional. Owner roles are proposed for team assignment; no named owners were agreed. The on-call responder is an incident owner, not automatically the owner of engineering assumptions.

| ID / provisional assumption | Validation condition / reconsideration trigger | Proposed owner |
| --- | --- | --- |
| A2.1 Single organization is enough for demo; team evidence is accessible. | Map authorized service/team boundaries; test cross-service evidence retrieval and cross-team denial. | Scope lead — name TBD |
| A2.2 Common application languages can be supported. | Reproduce, diagnose, repair and run tests per claimed language/framework; narrow claims where unsuccessful. | Remediation lead — name TBD |
| A2.3 Cloud target and platform connectivity suffice. | Demonstrate access to required deployment, repository and telemetry sources without prohibited access. | Integration lead — name TBD |
| A2.4 Logs, metrics, traces and history are sufficient and trustworthy. | Inventory sources, provenance and gaps; replay reference incident and missing-data cases. | Evidence lead — name TBD |
| A2.5 Real incident datasets can later be used. | Obtain permission, sanitize sensitive fields and check verified labels/outcomes before use. | Data lead — name TBD |
| A2.6 Synthetic fixtures reflect useful failure behaviour. | Establish known causes, repeatability and expected results; compare with sanitized incidents when available. | Evaluation lead — name TBD |
| A2.7 Disposable environments reproduce failures safely. | Test runtime isolation, branch/credential boundaries, configuration/dependencies and cleanup. | Security/remediation lead — name TBD |
| A2.8 CLI/API meets all required user journeys. | Exercise priority validation, progress inspection, intervention, PR approval and outcome recording. | Product lead — name TBD |
| A2.9 Simple single-service deployment is adequate. | Measure workload, latency and operating effort; reconsider orchestration/decomposition on bottlenecks. | Infrastructure lead — name TBD |
| A2.10 External models are capable and affordable. | Evaluate known incident cases and per-incident consumption against approved acceptance limits. | Model/evaluation lead — name TBD |
| A2.11 External providers can satisfy data handling requirements. | Confirm authorized data classes, no-training terms/settings, retention and each fallback's policy. | Security lead — name TBD |
| A2.12 Two or three concurrent sessions can remain independent. | Run simultaneous fixtures; check state/context isolation, resource consumption and overload. | Evaluation lead — name TBD |
| A2.13 Budget and termination limits can be set from observed workload. | Measure time, calls, cost, evidence progress and handoff usefulness; agree caps and extensions. | Product/evaluation lead — name TBD |
| A2.14 Provider substitution can preserve useful execution context. | Test comparable capabilities, privacy, costs, failure and resumption with approved providers. | Integration/model lead — name TBD |
| A2.15 Authorized reviewer is available when required. | Confirm response expectations, escalation route and safe waiting behaviour. | Scope lead — name TBD |
| A2.16 Persistent incident records fit an initial storage approach. | Measure retention, volume, retrieval access patterns and reliability before storage selection. | Data lead — name TBD |
| A2.17 Production recovery is independently observable. | Demonstrate evidence of defect resolution and healthy service after human deployment; define observation window. | Verification lead — name TBD |

### Open decisions carried forward

| Open item | Dependency or later work |
| --- | --- |
| Supported incident types and framework compatibility | Establish verified scope from reference scenario and representative test cases. |
| Permission isolation and sensitive-data rules | Define exact authorized reads/writes, cross-team access, provider disclosures, retention and sandbox enforcement. |
| Numeric budget, time, evidence and concurrency thresholds | Measure and agree before claiming performance; no arbitrary threshold inserted. |
| Missing data, unavailable models/reviewers, overload and resume | Define state transitions, handoff, escalation and cumulative resource limits. |
| Recovery and verification | Specify independent signals and observation period; retain Artifact 1 requirement for production outcome. |
| Incident versus session identity, temporary mitigation | Carry Artifact 1 unresolved definitions forward; no revision implied. |
| Named owners and agent disagreement records | Team must confirm ownership, add conversation links and record actual Claude/ChatGPT disagreements. |

## Appendix A — Question traceability

| Question | Focus | Artifact section |
| --- | --- | --- |
| Q2.1 | Initial organization scope | 2.1, 2.6 |
| Q2.2 | Supported application languages | 2.2 |
| Q2.3 | Cloud/private deployment | 2.1, 2.6 |
| Q2.4 | Monitoring integration | 2.1, 2.3 |
| Q2.5 | Data access permissions | 2.1, 2.3 |
| Q2.6 | Deployment and repository history | 2.2, 2.3 |
| Q2.7 | Real vs synthetic incidents | 2.2 |
| Q2.8 | CLI and HTTP API | 2.3, 2.6 |
| Q2.9 | Kubernetes justification | 2.3, 2.4 |
| Q2.10 | Microservice decomposition | 2.3, 2.6 |
| Q2.11 | Custom model development | 2.5, 2.6 |
| Q2.12 | GPU investment | 2.4, 2.5 |
| Q2.13 | Multi-tenant security | 2.1, 2.3, 2.5 |
| Q2.14 | Disposable execution | 2.2, 2.3 |
| Q2.15 | Infrastructure budget | 2.4 |
| Q2.16 | Model expenditure | 2.4, 2.5 |
| Q2.17 | Concurrent incidents | 2.4 |
| Q2.18 | Investigation duration | 2.4 |
| Q2.19 | Model unavailability | 2.5 |
| Q2.20 | Requirements vs assumptions | 2.7 |
| Q2.21 | Decision vs storage assumptions | 2.7 |
| Q2.22 | Architecture-invalidating assumptions | 2.5, 2.7 |
| Q2.23 | Decision recording and validation | 2.7, Appendix B |

## Appendix B — Engineering decision and conversation log

| Decision | Initial discussion | Follow-up outcome / rationale |
| --- | --- | --- |
| D2.1 Organization scope | Multiple independent organizations proposed. | One organization first; multi-tenant operation later. Reduces initial scope. |
| D2.2 Target language | Python and TypeScript mixed with implementation languages. | Common languages/frameworks intended; Python reference baseline; actual support provisional. |
| D2.3 Validation data | Real incidents preferred; fixtures misunderstood. | Synthetic fixtures first, then sanitized/authorized real data. |
| D2.4 Infrastructure | Kubernetes tentatively accepted. | Simple deployment; defer orchestration until justified. |
| D2.5 Interface and decomposition | CLI/API and single service preferred. | Retained; richer GUI and decomposition deferred. |
| D2.6 Model resources | External models; future fine-tuning/GPU. | Retained; reconsider on measured capability or cost need. |
| D2.7 Concurrency and budget | No defined capacity or model cap. | Two or three concurrent sessions proposed; priority-based resource allocation; caps still open. |
| D2.8 Safety | Human approval and isolated repairs. | Potential reviewer-unavailability conflict explicitly retained for confirmation; Artifact 1 authority boundary not changed. |
| D2.9 Decision governance | Discussion mixed engineering decisions with incident memory. | Separate engineering decision/assumption register; validation during implementation; named owners still pending. |

Conversation record: team discussion L2-D1 covered Q2.1–Q2.23; ChatGPT review identified twelve tensions and seven open discussion areas. L2-D2 covered all seven areas and refined scope, permissions, validation, infrastructure, resources, dependencies and assumption governance. This artifact is the ChatGPT consolidation of both. Conversation links and direct Claude responses have not been supplied; add one row per actual agent conversation and record any disagreements affecting decisions with the team's resolution. Do not infer agreement between agents.

## Appendix C — Acceptance and source register

- [x] Seven worksheet sections present.
- [x] All 23 questions mapped; unresolved answers explicitly identified.
- [x] Provisional assumptions and validation conditions recorded.
- [ ] Named owners assigned and validation conditions confirmed by the team.
- [x] Inherited Artifact 1 commitments retained; conflict about reviewer unavailability explicitly documented for confirmation.
- [ ] Agent conversation links and Claude/ChatGPT disagreement record attached, where applicable.
- [ ] Team review, sign-off and repository commit.

Reviewed by: ____________________    Date: ____________________

Sources:
- W: AI_SRE_Engineering_Worksheet_1 (1).pdf, pages 7–10 (Layer 2 questions, method and acceptance checks).
- A1: Artifact_1_AI_SRE_PRD(1).docx, sections 1.1–1.7 and appendices (inherited product boundaries).
- L2-D1: Pasted markdown(2).md, initial discussion of 23 questions.
- L2-D2: Pasted markdown(4).md, follow-up on seven open areas; physical file lines 9–107 (scope), 111–205 (permission), 207–303 (validation), 309–387 (infrastructure), 391–429 (resource limits), 433–505 (dependency failures), 507–580 (decision governance).

Editorial note: provisional owner roles, structured validation conditions, the explicit no-bypass resolution, conditional provider disclosure rules, and distinctions between demonstrated versus intended support are synthesis and safeguards for review, not additional commitments attributed to the team.
