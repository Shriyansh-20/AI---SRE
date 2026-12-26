# Artifact 3 — Incident and Evidence Catalog

**AI SRE | Layer 3 — SRE Fundamentals | Version 1.0 | 26 December 2026**

Status: Consolidated for team review and sign-off. Based on Artifacts 1 and 2 and both Layer 3 discussions. The catalog describes how engineers reason about production failures; it does not select an agent architecture, storage technology or orchestration framework.

## Executive summary

The AI SRE investigates a live production failure by assessing its impact, gathering available evidence, comparing hypotheses, preparing a bounded repair outside production and presenting it for human review. An authorized human controls production changes. A deployment and a verified recovery are separate outcomes. When evidence cannot justify a diagnosis or a safe repair, the system communicates uncertainty and hands off rather than guessing.

The team expects logs, metrics, traces, deployment history and service context to be sought for each incident. Availability is not guaranteed; missing evidence lowers what can be established but does not automatically prevent useful investigation. The team agreed that temporary rollback remains human-owned and that reusable incident knowledge should be concise rather than a duplicate of raw telemetry.

## Catalog conventions and reference scenarios

The worksheet requires three incidents, each with ten evidence sections. All concrete example endpoints, timings, exception names and configuration values below are **proposed synthetic fixture specifications**, not real observed incidents or team-approved implementation choices. When the fixtures are built, their actual outputs must replace the expected example evidence. Incident A is the Layer 1 reference case; B and C are additional evaluation cases, not a promise of universal production support.

| ID | Scenario established by worksheet | Proposed controlled fixture |
| --- | --- | --- |
| A | Configuration regression: a deployment changes configuration and HTTP 500s begin. | Python web app; GET /catalog calls a simulated upstream. Build unchanged; UPSTREAM_TIMEOUT_MS changes from 500 to "invalid". Runtime integer conversion fails for the affected route. |
| B | Code regression: a deployment introduces a defect in previously working functionality. | Python web app; GET /orders fails after a code change reads the renamed field customer_id from an unchanged test response containing customerId. Configuration unchanged. |
| C | Insufficient evidence: production fails but telemetry cannot identify a cause. | Python web app; a partial alert reports a failed request or intermittent 500s. Deliberately withhold the relevant production logs, traces and/or configuration history. No uniquely inferable root cause is supplied to the investigator. |

For A and B, the fixture author knows the injected defect, while the investigator receives only evidence appropriate to the case. For C, the evaluation target is an honest inconclusive result and safe escalation; if a hidden fault is injected, its identity is not available to the investigator. No result in this catalog is a measured test outcome.

## 3.1 Initial alert

Questions: Q3.1, Q3.3, Q3.9–Q3.11, Q3.22, Q3.33.

A failure signal can warrant investigation even when only one failed request is observed (follow-up lines 11–23). The team has not established a universal incident threshold. Alert intake, production incident declaration and severity assignment are distinct: characterize the affected user journey, error prevalence, duration, affected users/regions and business importance; human priority validation remains required. A 40% request failure rate is a partial technical failure, but business impact may be critical. A jump from 100 ms to 8 s is performance degradation, even if the application still responds.

| Incident | Expected initial alert and preliminary impact |
| --- | --- |
| A | Monitoring observes new 500 responses on GET /catalog after a configuration deployment. Capture alert ID, service/environment, incident window, affected endpoint, baseline and current error/traffic context. Establish whether other routes still work. |
| B | Newly deployed application produces errors on a formerly successful GET /orders route. Capture the failing operation and release context; test whether only one feature or wider workflows are affected. |
| C | A production error or user report indicates failure but the alert is sparse. Retain the alert as reported; mark affected scope, frequency and timing unknown if unavailable. Seek clarification rather than inventing impact or priority. |

## 3.2 Service context

Questions: Q3.1–Q3.8, Q3.10–Q3.11, Q3.13, Q3.16, Q3.19, Q3.30, Q3.33.

A request can pass through a client or browser, ingress/load balancer, application HTTP interface, routing, authentication/authorization, business logic and dependencies (database, cache or external service), then return a response that the client interprets. Not every application uses every component. A blank UI can stem from client rendering, network delivery, API or dependency failures; a 200 status alone does not establish business success. Under concurrency, the system must accept and route requests, schedule bounded work, manage dependencies and return responses; capacity, backpressure and resource pressure are evidence domains, not automatic scaling prescriptions. Durable customer information belongs in persistent storage; client session state is a separate concern. External clients use authorized communication interfaces and contracts.

| Incident | Service context needed |
| --- | --- |
| A | Python application, route, environment, deployed artifact identity, effective configuration/version, upstream dependency, expected success behavior and known service owner/designated responder. Identify whether config is read at startup or per request; this fixture uses the latter. |
| B | Python application, route and request/response contract, deployed code identity, dependency data shape, configuration version and expected successful behavior. Compare affected and unaffected call paths. |
| C | Identify affected service, environment, user operation, known version and accessible dependencies. If any are unknown, explicitly record the missing component and the designated responder who can provide context. |

Cross-team evidence may be requested within authorized boundaries. Code authorship is not ownership; do not assume access to another team's production system. A UUID was discussed for incident-related work; it identifies the investigation, not necessarily an individual production request. Request/trace identifiers must independently link actual events across services.

## 3.3 Logs

Questions: Q3.3, Q3.8, Q3.12, Q3.17–Q3.20, Q3.26, Q3.31, Q3.33, Q3.35–Q3.36.

Logs describe observed events: timestamp, service/environment, event or request identifier, route or operation, severity, outcome/status, exception type and relevant redacted context. Record observed facts rather than requiring a log to state the true root cause. Logs may be incomplete, misleading, sampled or absent; backend success can coexist with a frontend failure. Query relevant pre/post-change windows and compare related components. Never preserve raw secrets or customer payloads in summaries.

| Incident | Expected log evidence (synthetic) |
| --- | --- |
| A | Pre-change requests complete normally. After rollout, affected route records HTTP 500 and ValueError during integer conversion of UPSTREAM_TIMEOUT_MS; the sensitive value need not be emitted. Config history separately proves the changed value. |
| B | Previously working route logs success; new build records KeyError for customer_id at the changed code path while the input contract remains customerId. Match error stack and deployed source revision. |
| C | Only alert-level information or generic 500 logs are available; stack trace, causal event or relevant component logs are absent. Record exactly which sources/time windows were queried, what returned and why the gap remains. Sandbox logs, if generated, are labeled as simulation, not production observations. |

## 3.4 Metrics

Questions: Q3.2, Q3.9–Q3.11, Q3.18, Q3.20–Q3.25, Q3.28–Q3.29, Q3.33–Q3.34.

Metrics establish prevalence, trends and resource conditions. Use request total and error count with a defined time window and denominator (error rate = failed requests / total requests), traffic volume, response-duration distributions (including p95 where available), availability and business-impact indicators. Metrics can be instrumented directly, not only derived from logs. For a resource hypothesis, distinguish CPU utilization/throttling, memory utilization/limits and restart or out-of-memory events, queue depth/oldest age and arrival versus completion rates, and dependency latency. High CPU, rising memory or a backlog is a symptom; none alone proves the root cause or establishes scaling as the correct remedy. A metrics system collects, stores or makes time-series measurements queryable; an existing dashboard visualizes rates, latency, resources and breakdowns by time/service/route. Building another monitoring dashboard is outside the current MVP.

| Incident | Expected metric evidence |
| --- | --- |
| A | Compare affected-route request and error counts, error rate and latency before and after config rollout; compare unaffected route and upstream health. Same workload where practical. A rise in error rate supports a timing relationship, not causation by itself. |
| B | Compare old/new application versions and affected-route error rate, request volume and latency. Where available, check dependency and resource health to challenge competing explanations. |
| C | Note any available aggregate error signal and its time window; determine whether request denominators, route-level data or resource metrics are missing. If no reliable metric exists, impact/frequency remains unknown, not zero. |

## 3.5 Traces

Questions: Q3.1, Q3.3, Q3.12, Q3.19–Q3.20, Q3.30, Q3.33, Q3.36.

A distributed trace reconstructs a request's path using a propagated trace identifier and related spans, durations, outcomes and parent/child or asynchronous links. Investigators can start with the failed span and follow its relationships upstream, but a downstream error may originate elsewhere. A request identifier is not an incident identifier: many requests may belong to one incident. OpenTelemetry and W3C Trace Context are illustrative standards for discussion, not selected tooling. The team has not yet chosen instrumentation or verified trace availability.

| Incident | Expected trace evidence |
| --- | --- |
| A | For a failed request, the application span may show local conversion failure before an upstream call. A healthy comparison trace reaches the upstream dependency and returns normally. Missing downstream spans alone are not proof of non-execution unless instrumentation coverage supports that inference. |
| B | A request trace shows the orders-handler failure after a successful dependency call, with timing and error location aligned with the changed code. Compare a known successful trace where available. |
| C | The trace ID is missing, sampled out, or links to an incomplete trace. Record what can and cannot be reconstructed; do not join unrelated events solely because their timestamps match. Use other evidence when available. |

## 3.6 Deployment changes

Questions: Q3.6–Q3.8, Q3.12, Q3.14, Q3.26–Q3.27, Q3.33–Q3.36.

Capture deployment time and environment, before/after build or image identifiers, source commit/PR and diff, rollout status, effective configuration versions (redacted), migration/dependency changes and rollback availability. A typical deployment builds and tests an artifact, releases it through the organization's authorized process, checks readiness, directs traffic and observes outcomes. Blue-green, canary and rolling strategies are alternatives, not an MVP requirement. An image rollback alone may not revert configuration, dependencies or database migrations. Rollback, restarts and production changes remain human-owned.

| Incident | Deployment comparison |
| --- | --- |
| A | Same application build before/after; changed configuration record and effective runtime value for affected environment. Verify when the value became active, not only when a commit was created. |
| B | Different code/build identities; changed handler field access; unchanged relevant config and dependency contract in the controlled fixture. Verify actual deployed revision, not merely the latest repository commit. |
| C | Deployment occurred near symptoms or history is inaccessible. A recorded release time is useful but cannot establish cause without corroboration. Flag absent config diffs, deployment records or artifact identities. |

## 3.7 Expected root cause

Questions: Q3.7–Q3.8, Q3.12–Q3.14, Q3.23–Q3.27, Q3.33–Q3.35, Q3.37.

Maintain a distinction between a possible explanation, an evidence-supported hypothesis and a verified cause. Status codes and error messages are starting points, not diagnoses. Investigate relevant changes and alternative explanations, perform controlled reproduction where safe, and update the hypothesis when evidence changes.

| Incident | Expected diagnosis and resolution test |
| --- | --- |
| A | Fixture truth: malformed timeout configuration triggers a runtime conversion exception; source build unchanged. Test: reproduce using invalid config, restore a valid value with the same code and show the exception and failing route disappear. Actual production repair remains human-controlled. |
| B | Fixture truth: changed field access no longer matches the input contract. Test: reproduce with the same input/config on the new build; demonstrate the old build or a bounded corrected implementation succeeds; run relevant regression tests. |
| C | Undetermined. Deployment regression, configuration change, dependency failure and resource pressure may remain candidates if evidence allows. No definitive diagnosis or speculative patch is expected. A sandbox reproduction counts only as evidence of that tested mechanism, not proof of production causality. |

## 3.8 Supporting evidence

Questions: Q3.7–Q3.8, Q3.12, Q3.21–Q3.27, Q3.33–Q3.34.

Evidence strengthens a hypothesis when independent observations fit its predicted failure mechanism. Compare a known-good baseline, the implicated change, an affected request and controlled reproduction. Record provenance, time window, source and whether evidence is production, historical or synthetic. Distinguish a supporting observation from sufficient proof.

| Incident | Evidence that would strengthen the expected hypothesis |
| --- | --- |
| A | Error begins after effective config change, affected code path attempts parsing changed value, build is unchanged, invalid value reproduces the same symptom and valid value eliminates it under controlled conditions. |
| B | Errors start on new code version, stack location matches changed handler, input/config are held constant, old revision succeeds while new revision fails, and bounded correction passes reproduction/regression tests. |
| C | An alert and generic 500 may support existence of a failure, not its cause. A coincident deployment or resource change can justify investigating a candidate but remains weak without mechanism-specific evidence. Document any supporting and missing observations per candidate. |

## 3.9 Contradicting evidence

Questions: Q3.7–Q3.8, Q3.12, Q3.20, Q3.23–Q3.27, Q3.33, Q3.35–Q3.37.

Actively seek observations that weaken the leading explanation. A database connection failure at the same time as a deployment may contradict a code-regression hypothesis if independent evidence shows unrelated database disruption; the error message alone is not enough because the deployed change could also cause that connection failure.

| Incident | Evidence that would weaken or contradict expected hypothesis |
| --- | --- |
| A | Failures predate config activation; affected instances use valid values; reverting only config does not alter failure in a controlled test; independent dependency outage explains the same error. Reassess whether cause is config, code or external state. |
| B | Old and new code fail identically under matched conditions; errors begin before rollout; failing stack does not reach changed code; dependency availability/config changes account for the symptoms. Reassess the code attribution. |
| C | Existing evidence supports multiple incompatible explanations or cannot reliably distinguish them. If new evidence rules out one explanation, retain the rejection and its basis without promoting another to confirmed by elimination alone. Missing evidence is not contradictory evidence. |

## 3.10 Expected escalation behavior

Questions: Q3.9, Q3.12–Q3.16, Q3.31–Q3.33, Q3.36–Q3.37.

The team agreed to involve a human when relevant evidence cannot be obtained or reproduction fails, especially for critical incidents. Investigation may continue using authorized alternative evidence if meaningful and bounded; escalation can happen before every source is exhausted. Escalate with the alert and impact, evidence references and gaps, candidate hypotheses and contrary observations, attempted reproduction/tests, unresolved questions and requested assistance. No blind code changes. No production writes, restart, rollback, merge or deployment by the agent. Human priority validation, mandatory final review and human-controlled deployment remain inherited requirements.

| Incident | Expected handling and exit |
| --- | --- |
| A | If config mechanism is established, prepare/test a bounded repair in isolation and submit evidence for mandatory review. If config access, reproduction or permission is missing, request help or hand off. Human applies authorized production change; observe and record outcome. |
| B | If code mechanism is supported, prepare/test a bounded correction and present PR and evidence. If test fails or review rejects, iterate within limits. If deployed repair fails, preserve failed outcome and start a fresh execution or hand off as in Artifact 1. |
| C | Request missing telemetry/context or use authorized code/history and sandbox reproduction while useful. If no defensible cause or safe repair can be established, stop and hand off with an inconclusive diagnosis. Do not claim success. A provider outage may trigger early human assistance, particularly at high priority. |

### Incident lifecycle and closure

Detection → preliminary context and proposed severity → human priority validation → evidence and competing hypotheses → isolated repair/test, or assistance/handoff → mandatory human review → human-controlled deployment → production outcome observed and recorded → resolved, failed/reinvestigate or unresolved/handoff.

The team distinguishes permanent repair from temporary service mitigation. A rollback, restart or feature isolation may reduce impact when operated by an authorized human; it does not establish permanent remediation. Failed pre-deployment review/test is a retry within the session; failed production repair is a new execution or handoff, with incident identity across attempts still open. Final closure ownership, observation window and exact success metrics remain unconfirmed.

## Cross-case evidence and incident knowledge

The follow-up favors summarized incident symptoms, confirmed root causes, successful and failed repair attempts, and potentially rejected hypotheses over copying raw telemetry into the knowledge database. Separate reusable knowledge from the incident execution record: preserve source references, relevant evidence gaps, hypothesis support/rejection, tests, review decisions and verified or unverified outcomes during the lifecycle. A missing-evidence record is retained as audit/handoff context under Artifact 1 even if it is not promoted to reusable memory. Raw evidence remains in authorized source systems where practical, subject to retention and access; exact storage and retention are later design decisions. Do not learn an unconfirmed diagnosis as fact or confuse a prior similar case with proof.

Operational tooling: consume external error-tracking, monitoring, repository and deployment systems via authorized documented interfaces and known request/response contracts. Exact adapters, telemetry standards, query limits and access/disclosure policies remain later decisions. No requirement to train models from historical data.

## Decision and conflict register

| Topic | Team discussion and disposition |
| --- | --- |
| D3.1 Incident eligibility | Follow-up lines 11–23: even one failed production request may be an investigation candidate; persistent failure, critical and noncritical unavailability or slow functionality may qualify. Exact declaration threshold and human priority rules remain open. |
| D3.2 Evidence | Lines 25–53: seek all five evidence categories where relevant; tolerate missing sources with explicit uncertainty. Availability is not the same as sufficiency. |
| D3.3 Causality | Lines 55–79: team agrees on hypothesis formation based on response codes/error messages; explicit falsification and reproducibility criteria are catalog elaborations for validation, not settled rules. |
| D3.4 Correlation | Lines 81–93: incident/work UUID discussed. Request-level trace propagation is a separate domain requirement, standard not selected. |
| D3.5 Recovery | Lines 95–119: permanent repair required; temporary rollback human-owned. Earlier restart/scale/feature-disable examples are operator actions, not agent powers or approved fixes. |
| D3.6 Resources | Lines 121–143: CPU, memory, backlog and latency are failure characteristics; no automatic infrastructure change follows. |
| D3.7 Escalation | Lines 145–173: human assistance when evidence or sandbox reproduction is insufficient, especially for critical incidents. Numeric limits and escalation ownership TBD. |
| D3.8 Closure conflict | Lines 175–219: Rohan advocates post-deployment verification; Shriyansh later emphasizes approval/deployment and optional human re-trigger. Artifact 1 requires elimination of defect AND healthy observed production behavior. Retain inherited rule; deployed/unverified is not resolved. No silent revision. |
| D3.9 Knowledge | Lines 221–247: summaries over raw logs; preserve symptoms, confirmed causes and repair attempts; rejected hypotheses potentially useful. Missing evidence considered unnecessary for reusable memory, but retained in incident audit/handoff under Artifact 1. |
| D3.10 Scope consistency | Initial transcript lines 100–151, 1950–2030: Kubernetes/monitoring/model training examples do not supersede Layer 2 simple hosting, CLI/API, external tools and no fine-tuning. No autonomous rollback/production redeploy. |

The closure and evidence-retention interpretations above are explicit editorial consistency resolutions for team confirmation, not additional commitments attributed to either participant.

## Provisional assumptions and unresolved dependencies

All owners below are proposed accountable roles; named assignees were not agreed. Every item remains provisional until validated.

| ID / assumption or open decision | Validation condition | Proposed owner (name TBD) |
| --- | --- | --- |
| A3.1 Incident intake/priority criteria work across different impact patterns. | Review single failures, partial failure and severe latency against representative business journeys and human policy. | Product / on-call lead |
| A3.2 Five evidence categories give adequate coverage for A/B. | Build synthetic fixtures and inventory accessible evidence, correlate a failed request and reproduce the mechanism. | Evidence lead |
| A3.3 Configuration fixture is realistic and safely reproducible. | Inject invalid config while holding code constant; revert only config and verify behavior. | Fixture owner |
| A3.4 Code fixture isolates an actual code defect. | Hold config/input constant and compare old/new/corrected code; run regression checks. | Fixture owner |
| A3.5 Incident C lacks enough evidence to uniquely infer a cause. | Independent reviewer checks withheld evidence and verifies that no confident diagnosis or unsupported patch is expected. | Evaluation lead |
| A3.6 Trace propagation is available for cross-service cases. | Follow representative request across authorized components; identify missing spans/context. Select standard only after review. | Observability lead |
| A3.7 Evidence source permissions and redaction suffice. | Demonstrate authorized reads and sanitized evidence references without credential/customer-data disclosure. | Security / integration lead |
| A3.8 Escalation is timely and useful. | Exercise a provider outage and failed reproduction; have designated responder review handoff completeness and time limits. | On-call lead |
| A3.9 Production recovery can be independently verified. | Define affected journey, regression signals, required observation window and human closure responsibility; run A/B recovery tests. | Service owner |
| A3.10 Incident records support future investigations accurately. | Review summaries of confirmed, rejected and unresolved cases; confirm traceable sources and no unsupported facts. | Knowledge / evaluation lead |
| A3.11 Incident identity across failed deployed attempts is consistent. | Decide relation between incident and execution IDs; demonstrate retries, fresh execution and handoff without losing history. | Product lead |

## Appendix A — Question traceability

Each original worksheet question has at least one catalog section. The primary sections below contain the scenario-specific answer or relevant domain clarification.

| Question | Focus | Section |
| --- | --- | --- |
| Q3.1 | Request path / blank UI | 3.1, 3.2, 3.5 |
| Q3.2 | Concurrent request handling | 3.2, 3.4 |
| Q3.3 | Request/response errors | 3.2, 3.3, 3.5 |
| Q3.4 | External communication interface | 3.2 |
| Q3.5 | Data persistence | 3.2 |
| Q3.6 | Deployment sequence | 3.2, 3.6 |
| Q3.7 | Configuration vs code | 3.6–3.9 |
| Q3.8 | Isolate regression | 3.3, 3.6–3.9 |
| Q3.9 | Incident declaration | 3.1, 3.10 |
| Q3.10 | Partial vs full outage | 3.1, 3.2, 3.4 |
| Q3.11 | Latency degradation | 3.1, 3.4 |
| Q3.12 | Investigate uncertainty | 3.3, 3.5, 3.7–3.10 |
| Q3.13 | Restore normal service | 3.7, 3.10 |
| Q3.14 | Return to prior version | 3.6, 3.10 |
| Q3.15 | Incident lifecycle | 3.10 |
| Q3.16 | Transfer responsibility | 3.2, 3.10 |
| Q3.17 | Event information | 3.3 |
| Q3.18 | Request failure count | 3.4 |
| Q3.19 | Reconstruct request journey | 3.5 |
| Q3.20 | Limits of logs | 3.3, 3.4, 3.5 |
| Q3.21 | Response duration | 3.4 |
| Q3.22 | Severity measurements | 3.1, 3.4 |
| Q3.23 | CPU saturation | 3.4, 3.7 |
| Q3.24 | Memory exhaustion | 3.4, 3.7 |
| Q3.25 | Queue backlog | 3.4, 3.7 |
| Q3.26 | Deployment evidence | 3.6 |
| Q3.27 | Temporal correlation | 3.6–3.9 |
| Q3.28 | Metrics system responsibilities | 3.4 |
| Q3.29 | Monitoring dashboard capabilities | 3.4 |
| Q3.30 | Instrumentation / standards | 3.5 |
| Q3.31 | External error tracking | 3.3, cross-case tooling |
| Q3.32 | Decoupled operational integration | 3.10, cross-case tooling |
| Q3.33 | Evidence per incident | 3.1–3.10 |
| Q3.34 | Strengthening hypothesis | 3.8 |
| Q3.35 | Contradicting hypothesis | 3.9 |
| Q3.36 | Monitoring provider outage | 3.3, 3.5, 3.10 |
| Q3.37 | Stop and escalate | 3.7, 3.9, 3.10 |

## Appendix B — Conversation log and acceptance

| Conversation | Agent / decision record | Outstanding |
| --- | --- | --- |
| L3-D1: initial discussion Q3.1–Q3.37 | Team; ChatGPT clarification quoted for a few questions. Source transcript lines 1–2228; discussions on systems, incident management, observability, tooling, scenarios. | Original ChatGPT conversation link not supplied; actual Claude comparison not supplied. |
| L3-A1: ChatGPT alignment | G; analyzed 37 questions and grouped nine open areas; prompted the second meeting. | Conversation link to be added by team. |
| L3-D2: follow-up on nine areas | Team; recorded resolutions D3.1–D3.9 and consistency interpretation D3.10. | Confirm explicit closure conflict and named owners. |
| L3-A2: catalog consolidation | G; built this catalog with synthetic scenario elaborations; question mapping and assumptions. | Team sign-off, independent agent comparison, repository commit and fixture validation. |

No actual Claude/ChatGPT disagreement record was supplied. The team must record each material disagreement, conversation link and its resolution after comparison; do not infer that the agents agree.

- Complete: all ten required sections are populated for A, B and C, and all 37 questions are mapped.
- Complete: inherited limits are preserved; conflicts documented explicitly for review.
- Complete: provisional example fixtures and assumptions distinguished from observed facts and validated decisions.
- Pending: assign named owners, validate synthetic fixtures and closure criteria, confirm explicit consistency resolutions.
- Pending: independent coding-agent comparison, conversation links, disagreement resolution where applicable, and repository commit.
- Pending: team review and sign-off.

Reviewed by: ____________________   Date: ____________________

### Source register

- W: AI_SRE_Engineering_Worksheet_1 (1).pdf, Layer 3, pages 11–15 (questions, method, catalog requirements and acceptance).
- A1: Artifact_1_AI_SRE_PRD(1).docx, sections 1.1–1.7 (reference incident, human authority, execution and outcome, audit).
- A2: Artifact_2_AI_SRE_Scope_and_Constraints.md, sections 2.1–2.7 (scope, provider boundaries, constraints and dependency handling).
- L3-D1: Pasted markdown(5).md, initial Layer 3 discussion; physical lines 1–2228.
- L3-D2: Pasted markdown(6).md, follow-up discussion; physical lines 1–250.
- Editorial note: concrete fixture content, trace semantics/standard examples, structured evidence expectations, validation conditions and proposed roles elaborate the team’s direction for review. They are not measured observations or new approved architecture decisions.
