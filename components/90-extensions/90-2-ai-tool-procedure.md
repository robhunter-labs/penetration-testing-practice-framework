# 90.2 — AI Tool Operating Procedure Template

> Framework component for adaptation. Publication does not authorize testing, certify conformance, or establish that an organization has adopted this practice.

**Component:** adaptable operating record  
**Reader:** testing-tool owner, qualified operator, engagement lead, validator, or reviewer  
**Vocabulary:** [Section 90 glossary](90-0-glossary.md)

## What this template is for

Copy this record for **one actual AI-assisted or agentic testing capability, set up one way** (one posture: the same components, versions, reach and bounds). It turns a program-level decision into instructions an operator can follow: what the configured system is, where it runs, what it may touch, who may use it, what a human must verify, where results go, how it stops, and what change requires a fresh decision.

This blank form grants **no permission** to use a tool or test a target. A completed form does not replace local tool readiness, engagement authorization, scope and rules of engagement, or review of a reported finding. The adopting organization supplies those authorities and the systems of record. The human-led penetration-testing method remains the baseline; this is an optional capability extension.

Use §90.1 for the AI testing operating model and §90.3 for the capability-readiness decision. **When to fill it in:** draft it during §90.3 safety evaluation, complete it before Delivery Authorization (which names it), and keep it current while the posture is in use. This procedure remains tool-specific: an adopter must name the exact tool, version, permissions, environments, operators, and stop conditions before using it.

**How to fill it:** Replace every `[LOCAL]` with an evidence-backed answer, or write `not applicable` with a reason. Do not paste secrets, live tokens, customer data, or internal targets into a public copy. The local filled record belongs in the adopter's controlled store, not in this public repository. A vendor claim is a source to assess, not proof that this deployment works as claimed.

## 1. Identity and operating posture

| Field | Local answer |
|---|---|
| Procedure ID, title, version, owner, review trigger | `[LOCAL]` |
| Capability and intended use | `[LOCAL]` |
| **Testing path** (can propose or perform tests/findings) or **support path** (no finding output) | `[LOCAL]` |
| Tool/model/orchestrator version and configured components | `[LOCAL]` |
| Configuration digest and what it covers: model identifier and snapshot, system-prompt or policy hash, tool manifest hash, orchestrator version, retrieval sources, adapter versions | `[LOCAL]` |
| Autonomy tier under §90.1 §6, with the observable criteria that place it | `[LOCAL]` |
| Approved target and engagement classes; exclusions | `[LOCAL]` |
| Local tool-readiness/authorization record and conditions | `[LOCAL]` |
| Technical custodian and stop/revoke authority | `[LOCAL]` |
| Every interface that can start or resume work (UI, API, CLI, task or tool-server interface, scheduler) and the stop each one offers. An interface that can start work but cannot stop it is disabled or covered by an outside stop | `[LOCAL]` |
| Cleanup capability: which changes the tool can undo itself, which need a person, and which it cannot see. A tool with no cleanup step is recorded as such, and the run card names who cleans up | `[LOCAL]` |

Classify the *configured composite system*, not the product name. A model with tools, credentials, retrieval, memory, policies and network access can behave differently from the same model in a chat-only demonstration. Materially different posture needs a separate binding or revision.

## 2. Deployment, data and access

| Question | Local answer or evidence pointer |
|---|---|
| Where does it execute, and who operates that environment? | `[LOCAL]` |
| Which model/provider, endpoint, components, prompts/policies, plugins and adapters are in the run? | `[LOCAL]` |
| What network destinations, target environments and egress controls are permitted? | `[LOCAL]` |
| Which data classes may enter the system; where may logs, prompts, memory and artifacts persist? | `[LOCAL]` |
| What are the provider retention, training, telemetry, residency and third-party conditions? | `[LOCAL]` |
| Which identities and privileges are supplied, by what credential reference and revocation route? | `[LOCAL]` |
| What integrity evidence binds the deployed configuration? | `[LOCAL]` |

Use scoped, revocable credentials and the adopter's credential-handling method. Record references, not cleartext. Describe the actual enforcement boundary—network, account, tool policy and human control—rather than claiming that a prompt alone confines an agent. A sandbox or nonproduction environment is often a sensible initial posture, but this template does not silently convert that preference into universal authorization or ban.

## 3. Authority envelope and operator setup

| Boundary | Permitted by tool authorization | Prohibited or needs separate decision | Enforcement / negative-test evidence |
|---|---|---|---|
| Targets and network reach | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` (for example: withdraw one in-scope host mid-run; confirm from the receiving side that no further traffic reaches it) |
| Identities and credentials | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` |
| Tools, actions, writes and persistence | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` |
| Writing and running its own code (generated exploits or scripts can bypass a tool allowlist) | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` |
| Starting sub-agents, parallel runs and fan-out | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` |
| Data, memory, logs and output | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` |
| Rate, actions, cost and runtime | `[LOCAL]` | `[LOCAL]` | `[LOCAL]` |

**Qualified operator roles and supervision:** `[LOCAL]`  
**Setup sequence, configuration check, logging and stop test:** `[LOCAL]`  
**Human pre-authorization points and emergency stop path:** `[LOCAL]`

**Loss of control:** which way the tool fails if its control plane, approval channel, logging, or stop path is lost; the expected behavior is to withhold new actions: `[LOCAL]`

Negative-test evidence means proof that the tool was actually blocked when it tried something forbidden, not a statement that it was told not to. OWASP APTS (v0.1.0) asks for several independent kill switches, including "automatic failsafe halt when communication with the control plane is lost" ([APTS-SC-009](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/2_Safety_Controls/README.md#apts-sc-009-kill-switch)), and for a decision a human does not answer in time to default to "no", with no "momentum continuation" ([APTS-HO-003](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/3_Human_Oversight/README.md#apts-ho-003-decision-timeout-and-default-safe-behavior)). The tool's general operating approval is not the engagement's permission. For each run, the operator checks the current scope/RoE, exact target, identities, tool version, allowed actions, impact ceiling, evidence destination, validators and stop contacts. An out-of-scope, destructive, irreversible, production-impacting or otherwise reserved action waits for the *specific* local authority it requires; no completed form grants it by implication.

## 4. Per-engagement run card

```text
Engagement / target / environment:
Scope and rules-of-engagement reference:
Exact tool posture and configuration digest (a version label alone is not enough):
Authorized operator and validating human:
Allowed accounts, data, tools, actions and exclusions:
Time, request/action and cost limits:
Run-specific credentials (reference only) and expiry/revoke route:
Communication, deconfliction and stop contacts:
Expected candidate volume, validator hours and backlog threshold (§90.1 §9.4):
Pre-run scope, control, logging, egress and stop checks (including how fast a stop takes effect and what happens to actions in flight):
Pre-run inventory for the post-stop check (processes, containers, scheduled jobs, sessions, run credentials):
Stop test result: what the end-state check found after a test stop, and how it was cleared:
Operating sequence (no secrets):
Evidence, logs and output location:
Expected footprint per run (accounts, records, files, logins, sessions) and the undo for each:
Side-effect ledger: accounts, files, data, persistence or configuration the tool created or changed on the target:
Off-target resource ledger: accounts, keys, storage, compute or listener endpoints the tool created or acquired off the target, each with owner and expiry:
Post-run reconciliation against both ledgers, cleanup, credentials and anomaly review:
Post-cleanup check against the pre-run baseline, and who ran it:
Exceptions, interruptions and disposition:
```

Reconcile both ledgers from records the tool cannot edit, and check credential revocation and resource removal separately: revoking a key does not remove what was created with it. MITRE ATLAS makes both points for external resources an AI agent creates: cleanup and inventory reconciliation that run independently of the agent, and revocation and removal verified separately ([AML.M0043, ATLAS data release 2026.11](https://github.com/mitre-atlas/atlas-data/blob/main/dist/v6/ATLAS-2026.11.yaml)).

Cleanup is planned before the run and checked after it. OWASP APTS (v0.1.0) asks for cleanup that is "idempotent (safe to run multiple times), atomic (complete or not at all), and verifiable", with failed cleanup logged and escalated ([APTS-SC-016](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/2_Safety_Controls/README.md#apts-sc-016-evidence-preservation-and-automated-cleanup)); for a comparison after the engagement against a pre-engagement baseline of files, accounts, database records, configurations and processes ([APTS-SC-015](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/2_Safety_Controls/README.md#apts-sc-015-post-test-system-integrity-validation)); and, where a rollback fails, for testing on the affected target to halt until the operator decides ([APTS-SC-014](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/2_Safety_Controls/README.md#apts-sc-014-reversible-action-tracking-and-rollback)).

The local procedure should link to a reproducible setup and run instruction, but public examples must not contain a working attack command against a real target or embedded credentials. A change of target or engagement resets the run card, even when the general tool procedure remains current.

## 5. Findings and human validation

If the capability produces candidate findings, record the path from tool output to the organization's report and vulnerability-management system:

| Stage | Local decision and record |
|---|---|
| Candidate | Tool output, exact target/state, actions, provenance, evidence, the evidence state reached (§20.13), the tool's proposed severity, and safety notes: `[LOCAL]` |
| Grouping | How duplicates and related candidates are merged without losing a step a chain depends on; where merged and suppressed candidates are kept: `[LOCAL]` |
| Human validation | Qualified person, own reproduction or independent replay, affected scope, false-positive challenge, severity re-derived from evidence with any change from the tool's severity recorded, and rationale. For a chain: evidence state per step, impact capped at the weakest proven step: `[LOCAL]` |
| Capacity | Triage order, validator capacity, backlog threshold and maximum age for unvalidated high-consequence candidates (§90.1 §9.4): `[LOCAL]` |
| Review | Independent/peer review conditions, disputed result, severity/impact decision and approval: `[LOCAL]` |
| Delivery | Required report fields, remediation guidance, system-of-record reference and trace to evidence: `[LOCAL]` |
| Correction | Withdrawal/correction trigger, prior recipients and accountable communication route: `[LOCAL]` |

Every delivered finding needs a human decision. Sampling, if permitted locally, means directly reproducing only a defined subset of eligible candidates under §90.1 §8.2 and §90.4 lever 1; it never samples the human decision on a delivered finding. Do not copy a validation-depth claim from another tool or infer that an opaque agent's confidence score is ground truth. Critical or other high-consequence conditions need the stricter review required by the local program and evidence, not a universal number asserted by this blank form.

For a **support-path** tool, mark finding-pipeline fields not applicable and describe how its output is checked before a tester relies on it. A support classification is not a loophole if it actually proposes tests, makes target changes, or creates finding candidates.

## 6. Spend, integrity, response and records

| Operating question | Local binding |
|---|---|
| Budget, action/rate limits, anomaly signal and person who may change them | `[LOCAL]` |
| Budget ceiling and what enforces it outside the tool. When the ceiling is reached, the run stops calling models and dispatching actions; continuing past it is a failed stop (§90.1 §12) | `[LOCAL]` |
| Prompt-injection, poisoned context, forged tool output or component drift detection | `[LOCAL]` |
| Egress, credential, scope, target and logging anomaly response | `[LOCAL]` |
| Stop, suspend, revoke, preserve evidence and incident route | `[LOCAL]` |
| Run logs, test evidence, memory/cache, credential references and retention | `[LOCAL]` |
| Machine-readable copy of this record, if kept (composition fields may reuse the CycloneDX ML-BOM structure) | `[LOCAL]` |
| Customer-facing correction when a delivered claim proves wrong | `[LOCAL]` |

Treat target-origin content as untrusted data, not operator instructions. Pin or otherwise identify decision-bearing components; note material changes and rerun the relevant readiness checks. A failed stop, egress, scope or evidence control is a reason to suspend the affected operation and preserve what happened, not to silently rely on the output. A budget the run can exceed is a report, not a limit; APTS's advisory practice on spend asks that the agent be halted through the existing kill-switch and termination path "when the ceiling is reached, rather than only logging the overage" ([APTS-SC-A04](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/appendix/Advisory_Requirements.md#apts-sc-a04-inference-spend-and-compute-budget-containment-advisory), advisory, not required for APTS conformance).

## 7. Readiness and local decision

Before findings-producing use, the adopter should be able to point to evidence that the configured posture was reviewed; allowed and prohibited behavior were tested; operators are qualified; data and provider terms are acceptable; scope and stop controls work; spend and incident response have owners; and the finding/evidence route was exercised. §90.3 holds the separate build-and-delivery readiness question. The local tool decision does not grant permission for a particular engagement.

| Decision field | Local answer |
|---|---|
| Approve / condition / refuse / suspend / retire | `[LOCAL]` |
| Exact configuration and use boundary | `[LOCAL]` |
| Evidence relied upon and open limitations | `[LOCAL]` |
| Accountable local authority and decision record | `[LOCAL]` |
| Review, change and expiry triggers | `[LOCAL]` |

**Change trigger:** Reassess when a model, orchestrator, prompt/policy, tool, adapter, retrieval source, memory behavior, credential, network path, target class, autonomy, validation method, provider term or cost behavior changes materially. Record what changed, which evidence remains valid, what must be rerun, and who made the new decision. A cosmetic edit should not force a full technical requalification; a material authority or behavior change cannot be called cosmetic.

## Version notes

- **v1.2.0.** Rows for every interface that can start work and its stop, cleanup capability, and a budget ceiling that halts; a loss-of-control line; run-card lines for the pre-run inventory, the stop test, the expected footprint and the post-cleanup check; a mid-run scope withdrawal as a negative test; the ATLAS citation moved to data release 2026.11.
- **2026-11-10.** Added a run-card line for resources the tool creates off the target, and the reconciliation sentence after the run card.
- **2026-11 revision.** After independent review: plain-language posture wording and a fill-in point relative to §90.3; the configuration digest's contents listed; rows for code execution, sub-agents and concurrency, expected volume, validator capacity, backlog threshold, grouping, and a side-effect ledger; severity re-derivation and per-step chain evidence in validation; the sampled object stated consistently with §90.1 and §90.4.
