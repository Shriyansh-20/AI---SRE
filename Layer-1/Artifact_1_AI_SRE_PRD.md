# Artifact 1 — Product Requirements Document

AI SRE | Layer 1 — Problem Discovery | Version 1.0 | 9 December 2026

Status: consolidated draft for team sign-off. Based on four team discussions and the Engineering Worksheet, pages 3–6. No technology or architecture decisions are introduced.

### Executive summary

The AI SRE platform assists engineers in investigating live production incidents, generating evidence-supported repairs, testing them outside production and coordinating human-controlled remediation. Its purpose is to reduce manual engineering effort and user-facing disruption without delegating production authority to the agent. A repair is not successful merely because it is approved: its production outcome must be observed and recorded.

## 1.1 Problem statement

Questions addressed: Q1.1, Q1.3, Q1.4, Q1.7, Q1.8.

Production services may fail after a change has successfully reached production. Engineers must determine whether an alert is actionable, assess impact and priority, gather scattered evidence, identify possible causes, validate the diagnosis and coordinate a safe resolution. This work interrupts planned engineering tasks and prolongs disruption. An incorrect diagnosis or unnecessary repair can waste time, introduce regressions and increase business losses.

The platform targets live production failures rather than merely failed release pipelines. Business impact depends on the affected functionality, users, dependencies and duration. The primary value hypothesis is that the platform reduces investigation and remediation effort while contributing to faster, safe restoration of services.

### Reference scenario

An organization operates a web application. An engineer deploys a new version that changes a configuration value. The running application begins returning HTTP 500 errors and monitoring detects the incident. The demonstration and later artifacts must remain consistent with this scenario (worksheet p. 4). The original worksheet specifies Python; language support decisions are deferred to Layer 2.

## 1.2 Target users

Questions addressed: Q1.2, Q1.3, Q1.11, Q1.15, Q1.22.

| Role | Needs and responsibility |
| --- | --- |
| On-call / designated engineer (primary) | Receives actionable incident context, validates priority, provides context if needed and reviews proposed repairs. |
| Authorized reviewer / deployment operator | Evaluates evidence, changes and tests; authorizes and executes production changes through the organization’s process. Roles may overlap. |
| Service owner / engineering lead | Accountable for service response; observes progress, assists routing and resolves unclear ownership. |
| Management / support stakeholders | Consume incident status and outcome information as authorized; not assumed to have change authority. |
| End users (beneficiaries) | Experience restored functionality and reduced disruption; not direct platform operators. |

Ownership is organization-specific. Code authorship does not establish present responsibility. The MVP assumes a designated responder or accountable contact; intelligent owner discovery is deferred. Exact routing and access policies remain open.

## 1.3 User journey

Questions addressed: Q1.4, Q1.9–Q1.14, Q1.17, Q1.20–Q1.22.

- Receive the incident alert; collect preliminary evidence, affected service and impact context.
- Notify the designated engineer with findings and proposed priority; the human assigns or validates priority and may supply additional context. Preliminary investigation can proceed while awaiting priority.
- Investigate current evidence, recent changes and relevant historical incidents if available. Maintain competing hypotheses; record supporting and contradictory evidence and uncertainty.
- If evidence supports proceeding, generate and test an incident-specific repair in isolation. If evidence remains insufficient, communicate the gap, request assistance or hand off rather than modifying code blindly.
- Expose progress, checkpoints and evidence to the engineer; accept optional feedback without requiring continuous supervision.
- Present the proposed repair, source evidence and reproducible test results for mandatory human review. Rejection or requested changes leads to further work within the same session, subject to limits.
- An authorized human controls deployment. The agent does not deploy, even when instructed to do so.
- Observe and preserve the production outcome. If the defect is resolved and service is healthy, record success; otherwise record failure and initiate a fresh execution with prior context or hand off as appropriate.
## 1.3 User journey (continued)

### Execution and incident boundaries

The agent’s repair execution ends at approval; successful remediation is established only after production behaviour is observed. A rejected repair before deployment is a retry in the same session. The latest team discussion treats an unsuccessful deployed repair as a failed attempt followed by a fresh execution, described by the team as a new incident. Whether a continuous user-facing failure retains one incident identity across executions remains unresolved; this document does not silently choose an identity model.

Temporary restoration without permanent repair does not satisfy the team’s successful-remediation definition. Temporary restoration may still reduce user-facing disruption and should not be confused with permanent resolution. Responsibility for temporary mitigation and its exact reporting remain open.

## 1.4 Core use cases

Questions addressed: Q1.1, Q1.5–Q1.7, Q1.9–Q1.10, Q1.12–Q1.16, Q1.20–Q1.21.

| Use case | Expected product behaviour |
| --- | --- |
| UC1 — Alert and triage | Gather initial context, assess affected functionality and suggest priority; obtain human priority decision. |
| UC2 — Evidence collection | Gather relevant logs, metrics, deployment/change history, dependencies, code context and prior incident records where accessible. Preserve source references. |
| UC3 — Diagnosis | Distinguish possible causes, supported hypotheses and verified causes; rank/refine explanations using new evidence. History is useful but not mandatory. |
| UC4 — Isolated remediation | Produce a bounded repair for the incident; test it outside production and present evidence of results. |
| UC5 — Human collaboration | Provide inspectable progress, accept optional context and feedback, request help if blocked, and require final review. |
| UC6 — Outcome verification | Observe production after human-controlled deployment; record whether service behaviour and the defect have been resolved. Independent verification criteria remain open. |
| UC7 — Incident record | Preserve evidence, hypotheses, decisions, repair attempts, test results, approvals, deployment outcomes and handoffs throughout the lifecycle. |

## 1.5 Product boundaries

Questions addressed: Q1.6, Q1.11, Q1.13, Q1.15–Q1.16, Q1.19, Q1.22.

| Agent may | Human retains |
| --- | --- |
| Read authorized incident evidence; investigate, rank hypotheses and communicate uncertainty. | Determine or validate incident priority, including business context. |
| Generate and test bounded incident-related repairs outside production; present a proposed change for review. | Review correctness, maintainability, regression risk and test adequacy; approve or reject. |
| Continue non-blocking preliminary investigation; accept optional feedback and request assistance when blocked. | Decide how to handle exceptional situations, including manual handoff and escalation. |
| Observe production outcomes and record success or failure. | Control production changes and deployment; accountability remains with authorized people. |

The agent must not independently deploy to production, even after approval or explicit instruction. It must not bypass review, remove product functionality as a shortcut, undertake unrelated feature work or make broad architectural changes outside incident scope. Unsupported code modifications are excluded. Exact rules distinguishing legitimate repair from prohibited changes remain to be defined.

### MVP scope

The worksheet allows six months with a limited initial budget. The smallest useful product must demonstrate an incident-to-tested-repair workflow with human review and observable production outcome for the reference scenario. It includes initial evidence collection, diagnosis, isolated repair and testing, feedback, approval and outcome recording. Historical context is used when available. Automated ownership discovery and intelligent reassignment are deferred; the MVP uses a designated human contact. The exact supported incident classes and resource constraints are Layer 2 decisions.

### Demonstration (Q1.17)

Begin with the reference configuration change and observed HTTP 500 errors. Show alert intake, evidence, priority validation, a supported diagnosis, a proposed isolated repair, test results, human approval and human-controlled deployment. End by showing independent evidence of healthy production behaviour and recording the outcome. The exact observations and verification duration are open; approval or sandbox tests alone do not establish recovery.

## 1.6 Success definition

Questions addressed: Q1.3, Q1.8, Q1.12, Q1.15, Q1.17–Q1.18, Q1.20.

Successful remediation requires both elimination of the incident-causing defect and healthy production behaviour after deployment. A tested repair, a human approval and a successful deployment are intermediate outcomes, not sufficient proof of recovery. If production remains unhealthy, the remediation is unsuccessful and must be recorded accordingly. The platform should also record safe handoffs separately from incorrect repairs.

| Measure | What it demonstrates |
| --- | --- |
| Manual engineering effort | Time engineers spend investigating, repairing, reviewing and handling incidents compared with comparable human-only cases. |
| Service restoration / resolution time | Elapsed time from incident detection to restored service and, separately, permanent resolution. |
| Repair and approval outcomes | Tested repairs produced, accepted/rejected repairs, first-attempt success and number of iterations. |
| Production outcomes | Verified recovery, unsuccessful deployed repairs, recurrence and regressions affecting other functionality. |
| Safety and uncertainty | Safe handoffs, missing-evidence cases and unsupported or incorrect actions. |
| Business value | Engineering capacity saved and disruption or losses avoided, considered alongside operating cost and remediation risk. |

No numerical target has been approved. The discussed 60% tested repairs / 35% safe handoffs / 5% incorrect repairs example is hypothetical, not an acceptance threshold. A measured baseline and comparable incident categories are required before claims about improvement can be made.

## 1.7 Explicit non-goals

Questions addressed: Q1.5–Q1.6, Q1.14, Q1.16, Q1.19, Q1.22.

- Replacing human accountability or production deployment authority.
- General-purpose coding, unrelated feature development or autonomous architectural redesign.
- Guaranteeing resolution of every incident regardless of available evidence or controllability.
- Replacing existing monitoring and organizational incident-response processes.
- Intelligent owner discovery and automatic reassignment in the initial MVP.
- Selecting technologies, defining a technical architecture or specifying numerical reasoning thresholds in Layer 1.
## Appendix A — Question traceability

| Q1.x | Question focus | PRD sections |
| --- | --- | --- |
| 1 | Underlying problem | 1.1, 1.4 |
| 2 | Responsible people | 1.2 |
| 3 | Business, user and team impact | 1.1, 1.2, 1.6 |
| 4 | Current investigation journey | 1.1, 1.3 |
| 5 | Repetitive work to automate | 1.4, 1.7 |
| 6 | Human expertise vs automation | 1.4, 1.5, 1.7 |
| 7 | Information needed for root cause | 1.1, 1.4 |
| 8 | Incorrect diagnosis and fix | 1.1, 1.6 |
| 9 | Immediate capabilities after alert | 1.3, 1.4 |
| 10 | From explanation to repair | 1.3, 1.4 |
| 11 | Production authorization | 1.2, 1.3, 1.5 |
| 12 | Independent repair verification | 1.3, 1.4, 1.6 |
| 13 | Incomplete telemetry | 1.3, 1.4, 1.5 |
| 14 | Engineering platform responsibilities | 1.3, 1.4, 1.7 |
| 15 | Trust, evidence and controls | 1.2, 1.4–1.6 |
| 16 | Smallest useful implementation | 1.4, 1.5, 1.7 |
| 17 | End-to-end demonstration | 1.3, 1.5, 1.6 |
| 18 | Measurable outcomes | 1.6 |
| 19 | Prohibited actions | 1.5, 1.7 |
| 20 | Alert-to-recovery sequence | 1.3, 1.4, 1.6 |
| 21 | Preservation of information | 1.3, 1.4 |
| 22 | Human intervention points | 1.2, 1.3, 1.5, 1.7 |

## Appendix B — Provisional assumptions

All entries below are provisional, not verified facts. The transcripts did not assign named owners; suggested responsible roles are provided for team confirmation, not recorded as accepted assignments.

| ID / assumption | Validation condition | Owner (proposed role) |
| --- | --- | --- |
| A1 — Relevant telemetry is reachable and sufficient. | Inventory evidence sources and test access/completeness for the reference incident. | Evidence lead — name TBD |
| A2 — Useful historical incident records exist. | Inspect confirmed causes, resolutions and record quality; establish retention. | Evidence lead — name TBD |
| A3 — Contribution history identifies ownership. | Rejected as a general rule; verify designated contact independently. | Scope lead — name TBD |
| A4 — An accountable responder can be designated. | Confirm service routing, fallback and authorization with organization. | Scope lead — name TBD |
| A5 — Reference failure can be safely reproduced. | Demonstrate comparable failure and relevant environmental conditions outside production. | Remediation lead — name TBD |
| A6 — Investigation consumes substantial engineering effort. | Measure time distribution across representative human-only incidents. | Evaluation lead — name TBD |
| A7 — Human triage limits wrongly dismissed alerts. | Evaluate missed incidents and false alarms; human review is not a guarantee. | Evaluation lead — name TBD |
| A8 — Authorized humans are reachable. | Confirm response expectations, coverage and escalation for each severity. | Scope lead — name TBD |
| A9 — Human-only baseline can be measured. | Verify comparable historical timing and effort records. | Evaluation lead — name TBD |
| A10 — Engineers are primary operators; others consume outputs. | Confirm stakeholder roles and authorized visibility. | Product lead — name TBD |

Earlier estimates of two to three hours for overnight approval and six months of historical data are illustrative assumptions, not established service commitments.

## Appendix C — Open decisions and dependencies

| Unresolved item | Reason it matters / later layer |
| --- | --- |
| Incident identity across failed deployed repairs | Continuous outage vs fresh execution; affects lifecycle and metrics (3, 7, 8). |
| Evidence required for isolated repair | Explicitly left unknown in discussion 4; distinguish localization from causal verification (9, 11). |
| Retry and termination limits | Avoid infinite loops; define progress, exhaustion and handoff (8, 9). |
| Human unavailability and priority timing | Define wait, escalation, and distinction between response/restoration/resolution deadlines (2, 8). |
| Production outcome observation and independent verification | Identify observable signals, ownership and verification duration (8, 11, 12). |
| Temporary restoration / rollback boundary | Team excludes temporary restoration from successful remediation; mitigation responsibilities remain open (2, 3, 11). |
| Supported failure categories and dependencies | External failures may require handoff; define coverage and exclusions (2, 3). |
| Evaluation targets, cost and baseline | Set realistic acceptance thresholds; separate handoff from bad repair (2, 12). |
| Evidence preservation and access | Determine retention, authorized access and traceability requirements (3, 7, 10). |

### Appendix D — Decision history

| Discussion | Decisions / evolution |
| --- | --- |
| D1 — Initial 22 questions | Evidence and history, human judgment, safety, trust, current incident workflow; broad initial scope. |
| D2 — 11 tensions and 10 assumptions | Two mandatory human checkpoints, no autonomous deployment, history optional, ownership discovery deferred, isolated repair in MVP. |
| D3 — Six open questions | Corrected target to live production failures; preliminary investigation in parallel; transparent metrics; human approval ends execution. |
| D4 — Three open areas | Production outcome determines success; fresh execution after failed deployed repair; optional intervention; evidence gap reporting; no universal success target. |

## Appendix E — Conversation log and acceptance

The following is a reconstructed decision log from the team transcripts and ChatGPT reviews, not a claim that both required coding-agent conversations were completed.

| Questions / agent | Decision reached | Open items / owner |
| --- | --- | --- |
| Q1.1–22 / team + ChatGPT review | Initial exploration; identify tensions and assumptions. | See B–C; names TBD |
| Q1.2, 6, 11–19, 22 / team + ChatGPT review | Scope, approval boundaries, MVP, trust and uncertainty refined. | See B–C; names TBD |
| Q1.1, 6, 12–13, 16–18, 20–22 / team + ChatGPT review | Production scope corrected; checkpoints, evidence and metrics clarified. | See C; names TBD |
| Q1.6, 8, 12–19, 20–22 / team + ChatGPT review | Outcome-based success, retry boundary, optional feedback and safe handoff. | See C; names TBD |

Conversation links: not supplied; team to insert. Claude vs ChatGPT disagreements: no direct Claude conversation or comparison record supplied; team to complete if applicable. No formal sign-off is claimed.

### Acceptance checklist

- Complete — all seven required PRD sections present.
- Complete — all 22 Layer 1 questions mapped to sections.
- Pending — confirm named assumption owners and validation conditions.
- Pending — attach coding-agent conversation links and record any Claude/ChatGPT disagreements affecting decisions.
- Complete at problem level — consistent with reference production incident; open lifecycle and verification issues are explicitly recorded.
- Pending — team review, approval and save to repository.
Reviewed by: __________________________   Date: ______________

### Source register

- W — AI_SRE_Engineering_Worksheet_1 (1).pdf, pp. 3–6.
- D1 — Transcript Layer-1(1).txt, initial discussion.
- D2 — layer1_transcript.txt, tensions and assumptions follow-up.
- D3 — Pasted markdown.md, six open questions (especially lines 13–119, 125–229, 231–255).
- D4 — Pasted markdown(1).md, three open areas (especially lines 29–137, 149–211, 213–273).
Interpretation note: later team decisions take precedence where they explicitly revise earlier positions. Proposed owner roles, section mappings, measure definitions and the terminology distinction between incident and execution are editorial synthesis, not additional team commitments.
