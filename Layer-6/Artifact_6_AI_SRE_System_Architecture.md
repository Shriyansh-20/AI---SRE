# Artifact 6 — System Architecture Document

**AI SRE | Layer 6 — System Architecture | Version 1.0 | 30 December 2026**

Status: Consolidated draft for team review and sign-off. Built from Artifacts 4 and 5, retaining the scope of Artifacts 1–3. The initial and follow-up discussions establish the direction; process layout, responsibility interfaces and some technology boundaries are proposed architectural elaborations, not implemented or validated designs.

## Executive summary

The MVP is a modular monolith: one backend codebase with clear logical modules, an immediate incident intake API and independently running background workers. The team agreed to backend-owned asynchronous investigations, queue-based capacity management, concurrent independent incidents, durable checkpoints, two human review points, a monolithic initial deployment and a candidate technology stack. A shared codebase with separate API and worker processes is a proposed runtime layout, not a team-approved topology. Supporting data, workflow and isolated execution infrastructure do not imply a microservices product architecture.

The agent reasons about evidence, hypotheses, repair proposals and next investigative steps. The non-model workflow owns durable state transitions; trusted code enforces access, budgets, approval, validation, external effect reconciliation and execution policy. This split preserves earlier security requirements even where the team described the LLM as owning everything. Humans validate priority and authorization to investigate beyond the preliminary stage, review the tested repair, and control production merge/deployment/operations. Actual observed recovery is required before closure.

**Conventions.** AG = direction agreed by team; IN = inherited requirement; P = proposed editorial design or decision for review; O = open mechanism or unresolved choice. L11 = initial transcript (physical lines 1–566); L12 = follow-up (lines 1–664). Component IDs K01–K16 are logical responsibilities, not independent services. ADR entries distinguish agreed candidate acceptance from implementation validation.

## 6.1 Context diagram

Questions: Q6.9, Q6.12–6.14, Q6.18–6.20, Q6.34, Q6.36–6.39.

The platform is deployed for one organization. Its external actors are monitoring/alerting systems, authorized engineers and on-call reviewers, model providers, source and CI services, runbook sources, and production applications/telemetry providers. The platform uses scoped interfaces (including MCP where appropriate); it does not own the customer infrastructure or directly write production state. Human-controlled deployment is outside the agent boundary. CLI/HTTP API are the MVP interaction surfaces; a dashboard is optional, not a required frontend product.

```mermaid
flowchart LR
  M["Monitoring / alerting"] -->|alert| S["AI SRE platform"]
  U["Authorized reporter / on-call reviewer"] <-->|submit, inspect, approve| S
  S <-->|sanitized inference requests / results| L["Approved model providers"]
  S <-->|scoped read evidence| E["Production telemetry / deployment history"]
  S <-->|authorized docs| R["Runbooks / historical references"]
  S <-->|source read, proposal PR, test evidence| G["Repository / CI"]
  U -->|human-controlled merge / deploy| H["Existing production change workflow"]
  H -->|authorized production changes| P["Production applications"]
  P -->|observed health| E
```

Figure 1. Context: arrows denote authorized communication, not trust in content. Production modification has no arrow from AI SRE. External systems need explicit integration identities and permission checks.

## 6.2 Container / process diagram

Questions: Q6.1–6.8, Q6.10–6.11, Q6.17, Q6.21–6.22, Q6.23–6.26, Q6.30–6.35, Q6.38–6.39.

Proposed runtime model: API and worker entrypoints share Python modules, domain contracts and deployment version. They are separate processes with distinct resource and credential scopes; they can run on one initial host with supporting services. Temporal is the accepted candidate for durable workflows; its use as the task dispatch/durable scheduling mechanism is proposed, subject to a spike. No additional Redis queue or LangGraph runtime is assumed unless a demonstrated gap justifies it. The worker may use model reasoning in permitted activities; workflow state is not held in model context. Sandbox runs in an isolation boundary distinct from trusted processes.

```mermaid
flowchart LR
  U["CLI / HTTP client / alerts"] <-->|requests, status| A
  subgraph APP["One backend codebase / release (proposed runtime)"]
    A["API process"]
    W["Worker process"]
  end
  A <-->|transactional business records| D[("PostgreSQL")]
  A -->|start / signal| T["Temporal workflow service"]
  T <-->|task dispatch, progress| W
  W <-->|business records / audit| D
  W <-->|artifact references / content| O[("Artifact store (TBD)")]
  W <-->|mediated inference| M["Approved model providers"]
  W <-->|scoped read / permitted PR| X["External evidence / repository / CI"]
  W <-->|isolated inputs / results| S["Restricted sandbox"]
  W -->|metrics / trace events| V["Internal observability"]
  A -->|metrics / trace events| V
  T -->|workflow health| V
```

Figure 2. Process view. Storage for workflow engine internals, sandbox isolation technology, artifact store and production hosting topology remain deployment decisions. No model/sandbox access to the incident database or authorization credentials. Logical modules do not communicate through HTTP/queues merely because they are distinct; process boundaries determine transport.

### Intake, scheduling and lifecycle

| Stage | Contract / execution |
| --- | --- |
| Intake (AG/IN/P) | Authenticate source, authorize report, validate minimum context and detect exact duplicate; durably persist accepted incident and work-start intent before HTTP 202 with incident ID/status reference. 202 means accepted, not started/resolved. Reconcile dispatch failure; exact transaction/start mechanism TBD. |
| Preliminary triage (AG/IN) | Backend auto-starts permitted preliminary evidence collection, diagnosis and priority proposal after intake independent of client connection. Human validates priority and authorizes further work at first gate. |
| Investigation (AG/IN/P) | Workflow orchestrates dependent stages and bounded loops; independent incident tasks can progress concurrently. Agent proposes hypotheses, evidence requests and next steps; rules enforce limits and permissions. |
| Repair and second review (AG/IN) | Prepare isolated changes, run independent mandatory tests, create reviewable PR; authorized human approves/rejects exact revision and context. Approval wait persists without an active execution slot; remaining resources/expiry policy TBD. Feedback returns to workflow. |
| Deployment and recovery (IN) | Existing human-controlled pipeline executes protected merge/deploy. Platform observes and records post-deployment recovery, or continued failure/unverified state; no autonomous production change. |
| Resumption / cancellation (IN/P) | Checkpoint before/after significant operations; reconcile unknown external effects before repeat, preserve budgets and progress; authorized human interrupts, resumes or grants limited extension. |

Queue scheduling: L12 proposes first-come-first-served and independent concurrent work; A4 NFR-22 requires priority-aware pending workload and no automatic interruption of active work. Preserve priority-aware policy, with FIFO as a candidate tie-breaker among equal priorities (P). Active capacity and per-incident budgets are separately enforced, not implied by each other. Waiting approvals are not terminal states. Pending-work age, max active count and actual model/sandbox capacity remain unmeasured. No human needs to orchestrate the sequence of API calls.

## 6.3 Component diagram

Questions: Q6.3, Q6.6, Q6.9–6.22, Q6.28–6.29, Q6.34–6.39.

The diagram is a proposed allocation of logical responsibilities within the shared backend. The workflow executor, not the LLM, controls state changes and invocation of trusted modules. Arrows between modules show logical calls/events, not mandatory network services. Model responses and retrieved text remain untrusted; the model is not a security authority.

```mermaid
flowchart TD
 subgraph API["API entrypoint"]
   K01["K01 Intake / query"]
   K02["K02 Identity / policy"]
   K11["K11 Approval"]
 end
 subgraph WORK["Worker entrypoint"]
   K04["K04 Workflow / scheduling"]
   K05["K05 Model gateway"]
   K06["K06 Evidence collection"]
   K07["K07 Knowledge retrieval"]
   K08["K08 Diagnosis / repair reasoning"]
   K09["K09 Evaluation / trusted testing"]
   K10["K10 Sandbox manager"]
   K12["K12 Trusted effect dispatcher"]
   K13["K13 Recovery verifier"]
 end
 subgraph SHARED["Shared domain / platform modules"]
   K03["K03 Incident records"]
   K14["K14 Artifact management"]
   K15["K15 Audit / telemetry"]
   K16["K16 Resource policy / budgets"]
 end
 K01 --> K02
 K01 --> K03
 K01 --> K04
 K11 --> K02
 K11 -->|decision signal| K04
 K04 --> K16
 K04 --> K06 & K07 & K08 & K09 & K10 & K12 & K13
 K08 --> K05
 K09 --> K05
 K06 --> K02
 K07 --> K02
 K12 --> K02
 K09 --> K10
 K04 --> K03 & K14 & K15
 K05 --> K16
```

Figure 3. Component responsibilities and representative calls. Shared modules are invoked in the applicable execution context; approval is managed by trusted API/workflow code, not generated by the agent. Model gateway invokes only approved provider; dispatcher does not perform protected production changes; sandbox has no approval authority. See 6.6 and 6.7 for full boundary and ownership details.

### Boundary between agent reasoning and deterministic control

| Reasoning (model-assisted) | Platform-owned decisions (trusted code / human) |
| --- | --- |
| Select useful evidence, infer hypotheses, rank or revise candidate causes, suggest repair and further investigation | Accept incident, validate schema, verify references/actual tool outcomes, enforce role/resource access, dispatch permitted work, maintain authoritative records |
| Evaluate relevance, contradictory evidence and possible fixes; propose whether to continue | Apply independent evaluation/checks, control workflow transitions, stop/hold on authorization or resource limit, reconcile retries |
| Interpret human feedback and test results; summarize uncertainty and alternatives | Persist feedback, approval, exact revision and reviewer identity; enforce invalidation and route human-controlled deployment |
| Assess recovery from observed signals, with human service context | Record actual authorized observations; enforce closure criteria and audit, not belief score alone |

The same workflow can coordinate generation and verification, but the generator cannot change trusted baseline tests, self-authorize results or override independent gates. A separate LLM alone does not establish independence. Approval state and external completion are transactional facts, not estimated beliefs.

## 6.4 Technology selection

Questions: Q6.23–6.33. L12 lines 557–571 contains collective acceptance of the worksheet list, without detailed per-technology evaluation. The following records that acceptance as a provisional baseline, with fit criteria and unresolved implementation decisions. The candidate list is not a benchmark or procurement commitment.

| Responsibility / candidate | Team decision / fit and validation condition |
| --- | --- |
| Backend API — FastAPI | Accept candidate (AG). Validate immediate intake, request authorization, async dispatch, status endpoints under load. Do not run multi-minute investigation in HTTP request. |
| Validation — Pydantic | Accept candidate (AG). Validate structured input/output and required fields; semantic, evidence and authorization checks remain separate. |
| Database — PostgreSQL | Accept candidate (AG). Store structured business state, review, budget and operation references; verify atomic changes and restore. |
| ORM — SQLAlchemy | Accept candidate (AG). Validate transactions, concurrency, predictable queries and shared contracts across entrypoints. |
| Migrations — Alembic | Accept candidate (AG). Version schema changes, test upgrade/recovery and compatibility between API and worker releases. |
| Workflow — Temporal | Accept candidate (AG). Spike durable workflow start/dispatch, human wait/signal, crash/resume, cancellation, bounded retries, unknown external effects. Workflow service topology and engine persistence TBD. |
| Model providers — Claude and Tinker | Accept worksheet candidates for evaluation (AG). Claude hosted inference and Tinker suitability/access for current inference-only MVP must be verified; no training/fine-tuning permitted. Exact provider/model IDs, routing, pricing, data policy and fallback O. Do not claim both production-ready. |
| Retrieval — BM25 | Accept candidate (AG). Evaluate keyword retrieval against known runbook/incident fixtures with access-scoped corpus and provenance. RAG is retrieval plus generation, not a requirement for embeddings/vector DB. |
| Execution — restricted sandbox | Accept concept (AG/IN). Implementer and technology O; validate containment, dependency access, no production secrets/writes, baseline test integrity. |
| Metrics — Prometheus | Accept candidate (AG). Validate worker/queue, latency, errors, cost and guardrail event metrics without secret leakage. |
| Dashboard — Grafana | Accept worksheet candidate (AG). Internal engineering monitoring; not a commitment to a sophisticated customer GUI. Confirm transcription ambiguity. |
| Tracing — OpenTelemetry | Accept worksheet candidate (AG). Correlate incident, stage and tool outcomes across processes with sanitized attributes. |
| Local development — Docker Compose | Accept candidate (AG). Validate reproducible local startup of API, worker, datastore, workflow and applicable mocks; Compose does not itself establish secure sandbox isolation. |
| Dependency management — uv | Accept candidate (AG). Pin project dependencies and reproducible environments across developers, CI and runtime. |

Not established: exact model provider availability, isolated execution technology, object/blob store, optional vector search, authentication provider, queue/event broker outside Temporal, notification integrations, infrastructure hosting and data-retention policy. No independent technology is introduced merely because it is named in the worksheet. No external product documentation or implementation benchmark was used to verify candidate capabilities; each needs validation against the stated responsibility.

## 6.5 Architecture Decision Records (ADRs)

Questions: Q6.1–6.39. Compact ADRs record decision, rationale, alternative/trade-off and validation. AG applies to recorded agreement; P to architectural interpretation. They are not claims of implementation readiness.

| ADR / status | Context and decision | Alternatives / trade-off / validation |
| --- | --- | --- |
| ADR-01 — Architecture (AG/P) | Modular monolith initially; shared codebase with API/worker entrypoints proposed. | One synchronous process is simpler but couples intake and long tasks; microservices add operational complexity. Validate independent API availability and worker load; split only with evidence. |
| ADR-02 — Intake (AG/IN/P) | 202 after durable acceptance, backend-triggered workflow and observable progress. | Chained client endpoints or synchronous wait rejected for reliability; use durable dispatch intent/reconciliation, exact mechanism O. Test client disconnect and dispatch outage. |
| ADR-03 — Workflow / queue (AG/P) | Temporal candidate for durable workflow and task orchestration; LLM proposes steps under deterministic gates. | Core Python, Redis queue or LangGraph mentioned earlier; no redundant engine selected. Compare one-engine approach against demonstrated checkpoint/human-wait needs and overhead. |
| ADR-04 — Scheduling (IN/P) | Bounded active work, priority-aware pending policy; FIFO tie-breaker P; waiting approval releases active slot. | Pure FIFO discussed but conflicts with A4; unrestricted concurrency rejected. Load-test urgent arrival, fairness, waits and budget. |
| ADR-05 — State / audit (AG/IN/P) | PostgreSQL structured incident records via SQLAlchemy/Alembic; workflow system owns technical progress; audit protected. | Model belief cannot settle record conflict. Single business source of truth plus reconciled workflow history; validate crash/duplicate operation, migration and restore. |
| ADR-06 — Model access (AG/P) | Claude and Tinker candidate evaluation; proposed common interface with typed responses, usage metadata and permitted providers. | Direct per-module integrations easier initially but duplicate policy/accounting; validate provider fit without training and compare output/usage schemas. |
| ADR-07 — Retrieval (AG/P) | BM25 first candidate; distinguish internal knowledge retrieval from live evidence adapters/MCP. | Vector or hybrid retrieval deferred unless measured relevance gap; evaluate fixtures, source ACL and provenance. |
| ADR-08 — Execution isolation (AG/IN) | Restricted sandbox; trusted test gates independent of generator; no live write access/credentials. | Unrestricted shell, shared host or direct production execution excluded. Isolation technology O; validate A5 ST04–07, ST12. |
| ADR-09 — Human authority / dispatcher (AG/IN/P) | Two human gates, scoped tool dispatcher, human-only protected merge/deploy; separate post-deployment verifier. | Automatic production operation or self-approval conflicts with A5; validate revised patch, denied actions and recovery outcomes. |
| ADR-10 — Artifact storage (P/O) | Incident references and metadata in relational DB; candidate protected blob/object storage for large content. | DB binary content simplest at low volume; vector index is retrieval aid, not authoritative artifact store. Validate size, retention, missing-reference and restore behaviour. |
| ADR-11 — Observability (AG/IN/P) | Prometheus/Grafana/OpenTelemetry candidates; telemetry emitted automatically, human operator monitors platform. | Manual observation alone insufficient for reproducible latency, failure and budget measures. Dashboards internal; validate stuck workflow and provider failures. |
| ADR-12 — Local development (AG) | Docker Compose and uv candidates for consistent dev environment/dependencies. | Manually installed dependencies less reproducible; orchestration platforms deferred. Validate startup/reset from clean checkout. |
| ADR-13 — API validation (AG/IN) | FastAPI and Pydantic candidate pairing; trusted semantic/policy validation separate from model evaluator. | Raw schemas/manual checks or alternate Python framework; compare maintenance and acceptance testing. |
| ADR-14 — Scope / infrastructure (IN/P) | Keep simple single-organization operation, omit unnecessary distributed services; use existing model APIs, no training. | Kubernetes, independent database per module, extra brokers, custom model training and distributed microservices deferred. Revisit with measured bottleneck, isolation need or separate release requirement. |

## 6.6 Component ownership

Questions: Q6.9–6.22, Q6.36–6.39. Proposed logical component boundaries and accountable roles; no individual engineering owner was assigned. API and worker use common modules where appropriate, without granting all credentials to both. “Owner” means authority over responsibility and data contract; not necessarily deployment unit.

| Component / proposed location | Input → output / authority | Proposed accountable role (name TBD) |
| --- | --- | --- |
| K01 Incident intake/query — API | Alert or manual report → accepted incident/status; validate request, dedup and durable dispatch. No model call on acknowledgement path. | API/domain lead |
| K02 Identity/policy — shared trusted module | Identity, operation/resource → allow/deny; own role/service scope and credential mediation; model cannot grant permissions. | Security/identity lead |
| K03 Incident records — shared | Valid transition → durable business record, version/ID; own incident state, hypothesis references and state conflict handling. | Domain/data lead |
| K04 Workflow/scheduler — worker + workflow service | Start/signal, checkpoints, policy → scheduled activity, next permitted stage, wait/stop/resume. Own technical progress and reconciliation. | Reliability/workflow lead |
| K05 Model gateway — worker/shared activity | Sanitized typed request → normalized output + usage/provider metadata; approved routes, provider errors, guarded transmission. | Model/integration lead |
| K06 Evidence collection — worker | Scoped query/need → source observations with timestamps, provenance, error status. Connectors enforce scope; reasoning may request more. | Integration/evidence lead |
| K07 Knowledge retrieval — worker | Scoped search → relevant authorized runbook/incident references. Own version/freshness/access; no model training. | Knowledge lead |
| K08 Diagnosis/repair reasoning — worker | Observations and feedback → competing hypotheses, proposed diagnosis, repair and next-step suggestions. No authority over approvals or effects. | Model/domain lead |
| K09 Evaluation/trusted testing — worker, independent gates | Proposed diagnosis/revision + trusted checks → evidence sufficiency/test results, contradictions and readiness. Agent cannot modify gate/baseline. | Verification/service lead |
| K10 Sandbox management — isolated execution boundary | Scoped source/config/test job → isolated artifacts, recorded execution outcome and cleanup. No host/production privileges. | Platform/security lead |
| K11 Approval management — API/shared | Authorized human decision + review context → validated, revision-bound decision and workflow signal; check drift, expiry, revocation. | Review/identity lead |
| K12 Trusted effect dispatcher — worker | Permitted operation, policy and identity → auditable result or unknown state; reconcile before repeat; create allowed PR only, never protected merge/deploy. | Integration/security lead |
| K13 Recovery verifier — worker + human | Authorized pre/post health evidence and deployment reference → recovered/failed/unverified assessment; enforce actual recovery requirement. | Service/reliability lead |
| K14 Artifact management — shared | Sanitized evidence/diff/test output → scoped reference, retention lifecycle and availability result. Storage technology O. | Data/platform lead |
| K15 Audit/telemetry — shared | Trusted event + metadata → protected timeline, metrics, traces. No agent deletion/modification; no unrecordable consequential effects. | Reliability/security lead |
| K16 Resource policy/budgets — shared | Usage, limits, active slots, human extension → admit/deny/reservation and cumulative accounting; no LLM self-extension. | Platform/budget lead |

Production writes are owned by authorized human operators and existing organizational workflows outside the agent boundary; human review does not delegate that authority. Multiple logical responsibilities may be implemented in the same module/process so long as separation of privilege, test authority and state contracts remains enforceable.

## 6.7 Trust boundaries

Questions: Q6.9, Q6.12–6.20, Q6.25, Q6.30, Q6.36–6.39. Map to A5 B01–B08 and C01–C12. Design assumes every model input/output, retrieved text and generated code may be hostile. Enforce controls at each crossing rather than only at the final stage.

| A5 boundary | Architectural enforcement / data flow |
| --- | --- |
| B01 User → platform | K01/K02 validate identity, role, service/action entitlements; separate report/view/approve. No UI-only authorization. |
| B02 Evidence → model | K06/K07 record provenance, scope and freshness; K05 screen/redact before transmission; K09 checks unsupported claims. Trusted source ≠ trusted instructions. |
| B03 Model → tools | K04/K12 gate proposed action, input schema, policy and budgets; K02 checks scope; no automatic self-grant or unauthorized calls. Human access-grant granularity TBD. |
| B04 Tools → external resources | Scoped credentials outside model, per-resource and destination controls K02/K06/K12; permit defined reads/PR effects, no arbitrary URLs, SQL or live writes. |
| B05 Generated code → sandbox | K10 isolates filesystem/credentials/network/resource scope; K09 uses independent trusted tests, no host or production reach. |
| B06 Repair → verifier/review | K09 records actual test results; K11 binds authorized decision to revision, target, context and validity. Patch change triggers re-review. |
| B07 Approval → production | K11/K12 cannot authorize protected production operation by agent. Human-controlled existing pipeline performs deployment; K13 observes recovery read-only. |
| B08 Runtime → storage/audit | K03/K14/K15 restrict access, sanitize and protect records; operation identity, revision and outcome preserved; pause if consequential action cannot be durably recorded. |

Platform telemetry is separate from customer evidence, accessible to authorized platform operators; no recursive AI SRE required to monitor itself. Automatic instrumentation is distinct from human triage. Exact deployment identity, authentication, approval expiry, data policy, sandbox egress and credential management remain open. Review with A5 ST01–ST15 before production access.

## 6.8 Alternatives and trade-offs

Questions: Q6.1–6.8, Q6.23–6.39.

| Alternative | Benefit / drawback | Decision or trigger to revisit |
| --- | --- | --- |
| One synchronous API process | Simplest deployment; long work couples request lifetime and worker availability. | Reject synchronous investigation lifecycle (AG); test durable asynchronous intake. |
| One codebase, API + worker processes | Shared domain logic and release discipline; distinct execution capacity; need coordination, compatible schema and failure recovery. | Proposed implementation of agreed modular monolith; verify resource isolation and deployment pipeline. |
| Separate deployable microservices | Independent scaling and releases; additional network contracts, distributed failures, observability and data consistency work. | Defer until resource, trust or release requirements demonstrate need; sandbox isolation is a separate security boundary now. |
| Temporal vs Python/Redis queue vs LangGraph | Durable workflow candidate has operational cost; simple queue needs explicit durable state and wait/reconcile; agent graph may help reasoning but not replace effect policy. | Temporal accepted candidate; validate first; no extra framework by default. |
| DB-only vs object/blob store vs vector index | DB straightforward transactional metadata; bulk payloads can increase backup/storage load; blob storage adds lifecycle/consistency; index improves search only. | Proposed references + evaluate object store; vector DB deferred pending retrieval test. |
| Direct provider calls vs common gateway | Direct simpler per integration; repeated provider schemas, cost and access checks; gateway centralizes controls but adds adapter work. | Proposed common interface, not separate service; evaluate two approved inference providers. |
| Manual monitoring vs instrumentation | Human diagnosis remains useful; manual-only data cannot reliably support performance and fault acceptance tests. | Human owns response; instrument platform automatically, internal telemetry restricted. |

### Follow-up decision and consistency register

| Decision / source | Consolidation and remaining issue |
| --- | --- |
| D6.1 Intake (L12 9–125) | AG: backend auto-trigger, queue, progress status, two human gates. Clarify 202 at durable intake, 200/other valid response for later recorded action; not awaiting LLM or human. Durable start mechanism O. |
| D6.2 Orchestration (127–225) | AG: defined workflow, human-assigned budgets/extensions, wait for approval; workflow actually handles pauses. Conflict: LLM controls retries/approval. IN: platform enforcement, model proposes. LangGraph/core Python/Redis mentioned; later Temporal candidate P as single scheduler. |
| D6.3 Capacity (227–261) | AG: independent concurrency, approval wait releases slot, per-incident limits. Conflict FIFO vs A4 priority; retain prioritized pending work, FIFO tie-break P; no auto-preemption. |
| D6.4 Deployment (263–273) | AG: monolith initially, microservices later. P: shared backend API and worker processes; not yet decided in L12 605–607. |
| D6.5 State (279–309) | AG: stored breakpoints, status, timestamps. Conflict: LLM owns all states, belief resolves conflicts. IN/P: durable authoritative records and workflow progress; unknown external effect reconcile not local status guess. |
| D6.6 Providers (317–347) | AG: choose models per reasoning step, eval pipeline, human fallback. Conflict: LLM validates/handles secrets, costs. IN: trusted gateway/policy, no direct credentials or self-validation; provider routing O. |
| D6.7 Evidence (349–393) | AG: knowledge retrieval distinct from external metrics/logs, RAG/MCP discussed. P: scoped connectors, trusted provenance and normalization; model relevance scoring only. |
| D6.8 Diagnosis (395–433) | AG: re-ranking mechanism, perhaps different LLMs, no routine human at each step. O: evaluation independence. IN: contradictory evidence, uncertainty and gate before action; no model self-approval. |
| D6.9 Repair (435–489) | AG: deployment engineer sandbox ownership, limited PR creation, human review, recovery may involve human/LLM. Conflicts: generator controls verification, same production sandbox access, human review alone. IN: independent baseline tests, no production creds and separate trusted enforcement, actual recovery verified. |
| D6.10 Artifact/telemetry (491–555) | AG: link artifacts to incident ID, RBAC, internal platform monitoring by human. O: database vs vector/object store and retention. IN: automated metrics/audit required; platform telemetry restricted, not absent. |
| D6.11 Stack (557–571) | AG: collective worksheet candidate agreement. No detailed per-row ADR rationale provided; ADRs above supply provisional rationale/validation. Tinker inference suitability and sandbox implementation O. |
| D6.12 Views (573–657) | AG: external monitoring/models/repos; queues/workflow and prior memory. Logical process allocation and exact trust boundaries explicitly not decided; diagrams/ownership proposed, not team approved. |

### Provisional assumptions and validation register

| Assumption / open question | Condition to validate / proposed accountable role (name TBD) |
| --- | --- |
| A6.1 Shared backend plus separate runtime API/worker meets MVP scope. | Demonstrate independent request handling with worker load/failure, review shared module dependency rules. Platform lead. |
| A6.2 Durable acceptance and workflow start can be reconciled. | Crash between DB commit and workflow start, replay exact alert, prove one active investigation and traceable status. Workflow lead. |
| A6.3 Temporal covers durable orchestration without a second queue/graph runtime. | Spike start, wait/signal, cancel, retry, budget, restart, unavailable dependency and unknown side effect. Reliability lead. |
| A6.4 Pending priority and active capacity remain bounded. | Workload test urgent arrival and paused/awaiting-review cases; establish cap and fairness/limit policy. Platform lead. |
| A6.5 Provider gateway can support approved inference-only providers. | Verify actual capability, access, model IDs, response/usage shape, data policy and cost; no training. Model/security lead. |
| A6.6 BM25 and authorized connectors provide sufficient evidence. | Test A–C fixtures with known relevant runbooks, missing/conflicting evidence, permissions, freshness and source provenance. Evidence lead. |
| A6.7 Isolation and independent verification are practical. | Demonstrate A5 ST04–07 and ST12 using mock secrets, trusted test baseline, blocked external access and cleanup. Security/verification lead. |
| A6.8 Approval and external execution state are authoritative. | Test stale/changed revision, revoked permissions, duplicate PR after lost response and audit outage (A5 ST10–14). Review/reliability lead. |
| A6.9 Large content can be retained without unsafe data persistence. | Benchmark sizes/backup/restore, choose store, test missing references, entitlement and deletion/retention. Data lead. |
| A6.10 Platform telemetry supports human operations and acceptance. | Simulate stuck worker, high queue, provider timeout and budget cap, trace safe events without leakage. Reliability lead. |
| A6.11 Local stack is reproducible and affordable. | Start from clean checkout, run fixtures and document dependency/host requirements and monthly cost. Engineering lead. |

## Conversation log and acceptance

| Conversation / questions | Decisions / outstanding topics |
| --- | --- |
| L6-D1 — Initial discussion (Q6.1–6.17, partial C) | L11 lines 1–566; asynchronous direction but sequencing/process/component distinction unresolved, B incomplete. |
| L6-A1 — ChatGPT alignment (G; Q6.1–6.39, twelve discussion areas) | Clarified interfaces, process vs module and responsibility-first design; conversation link to be supplied. |
| L6-D2 — Follow-up (all twelve areas) | L12 lines 1–664; monolith, workflow, two gates, candidate stack; D6.1–D6.12 capture conflicts and open allocations. |
| L6-A2 — ChatGPT consolidation (G; sections 6.1–6.8) | Proposed diagrams/roles, 14 ADRs, 11 assumptions and trust boundary mapping. Named owners, comparative Claude response, validation, repository commit and sign-off pending. |

- Complete: eight required worksheet sections; 39 question references across sections; three architecture views, 14 candidate technologies, ADRs, component ownership, trust boundaries and alternatives.
- Complete: source-based decision register, cross-layer conflicts and assumption validation conditions. Candidate acceptance is not an implemented architecture.
- Pending: team ratification of proposed process/component layout, scheduler policy, trusted enforcement responsibility and storage/dispatch mechanism; technology spike results, exact integrations, named owners and security/requirements validation.
- Pending: independent Claude comparison and agreement/disagreement record, conversation links, repository commit and reviewer sign-off. No separate Claude output or benchmark was supplied; no claim of completed tests or approvals.

Reviewed by: __________________________    Date: __________________________

## Source register

- W: AI_SRE_Engineering_Worksheet_1 (1).pdf, pages 25–29 (questions Q6.1–6.39, candidate stack, architecture views and acceptance criteria).
- A1–A3: Product Requirements Document, Scope and Constraints, Incident and Evidence Catalog (scope, human authority, incident evidence and fixtures).
- A4: Artifact_4_AI_SRE_Requirements_Specification.md, FR-01–15, NFR-17–27, QR-28–34 (durable intake, state, limits, priority, audit and recovery).
- A5: Artifact_5_AI_SRE_Threat_Model.md, B01–B08, C01–C12 and ST01–ST15 (trusted enforcement, isolation, approval, sensitive data, retry and audit).
- L11: Pasted markdown(20261230-083500).md, physical lines 1–566; initial discussion.
- L12: Pasted markdown(20261230-090924).md, physical lines 1–664; follow-up.
- Editorial elaboration: diagrams, process boundaries, component IDs and interfaces, per-candidate ADR rationales, validation conditions and role assignments are proposed designs. No technology implementation, performance validation or security tests have been completed.
