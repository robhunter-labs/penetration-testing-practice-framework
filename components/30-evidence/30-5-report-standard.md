# 30.5 — Penetration test report: standard and template

> Framework component for adaptation. Publication does not authorize testing, certify conformance, or establish that an organization has adopted this practice.

A penetration-test report is a deliverable an author produces and a reviewer defends. This component gives the **author** a fixed required-content skeleton and a fill-in template, and gives the **reviewer** a claim-by-claim check that every rating and assertion is earned before anything is delivered. It is a reporting standard, not a testing methodology and not a disclosure authority — a vulnerability that needs to leave the adopting organization follows [coordinated disclosure (§50.1)](../50-support/50-1-coordinated-disclosure.md); an external or auditor request for a report follows [audit and external information requests (§50.5)](../50-support/50-5-audit-handling.md).

## The central rule

**No claim ahead of its evidence.** A finding does not ship on a published-advisory or CVE mapping alone; a severity that departs from the base score shows both the base score and the reason; an impact stated in business terms is traceable to a technical observation. Elegant writing never converts an untested possibility into a stated fact.

## Part 1 — Required report content

Every report carries these sections, in this order. Depth varies with the engagement; the skeleton does not.

1. **Executive summary** — for leadership and risk owners. Business risk in plain language: what was tested, the headline outcome, the most material exposures, and overall posture. No raw technical detail.
2. **Engagement overview** — scope (assets / URLs / endpoints and the declared depth of testing), objective, dates and window, the methodology referenced, the authorization relied on (the adopter's authority-to-operate plus the engagement scope and rules of engagement), the limitations and caveats that bound the result, and a statement of totality: whether testing covered the whole defined scope, naming any in-scope item that was partial, blocked, or not tested. [CREST Defensible Penetration Test §10](https://www.crest-approved.org/wp-content/uploads/2022/12/CREST-Defensible-Penetration-Test-v5-2.pdf) lists a statement of totality among its minimum reporting elements; the coverage matrix in the archive (§30.1) is its source.

   The overview also carries an AI-use statement: whether AI-assisted or agentic tools were used, in which phases, at which autonomy tier (§90.1 §6), and how their output was validated; or "none". This is a minimum statement. §90.4 lever 7 still sets how much more to disclose.

   Where the report names a testing guide or catalog as the methodology, it gives the edition and says which of the guide's categories were applied, partly applied, or not applied, drawn from the same coverage matrix. Naming a guide is not a claim that all of it was tested (§20.1). The [WSTG v4.2 reporting chapter](https://wstg.owasp.org/v4.2/5-Reporting/) lists the test methodology used and a checklist of the tests conducted among the appendices a report can carry.
3. **Findings** — one per issue. Each finding records: title · severity (a named scoring model's base result plus a contextual rating) · affected component · impact (business and technical) · **evidence** · reproduction steps · remediation · references (e.g. CWE / OWASP / CVE). See the evidence and severity rules below.

   Where one finding covers several affected instances, it lists them and says which were proven and which are inferred from the shared cause (§90.5 §1); inferred instances are *Possible, not tested* (§20.13) and do not move the rating; whether they become one remediation item or several is a decision for the program that owns remediation.

   **Where a tool proposed candidates.** Give counts at three rungs: claimed by the tool; checked by a second route (an oracle the tool could not write to, or an independent replay, §90.1 §8.6); accepted by a qualified person. Only accepted items appear as findings. Candidates not accepted are archived with their ruling (§30.1). They are not reported as findings or as coverage. The rungs match the provenance labels *asserted*, *observed* and *decided* (§90.1 §8.7), so a reader who sees a large candidate count can tell how much of it a person accepted. OWASP APTS (v0.1.0) requires raw evidence behind every finding ("AI-generated summaries MAY accompany evidence but MUST NOT replace it", [APTS-RP-001](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/8_Reporting/README.md#apts-rp-001-evidence-based-finding-validation)) and a provenance chain for each finding back to its discovery path ([APTS-RP-004](https://github.com/OWASP/APTS/blob/0c2b7d05371bcbb006aa5d3799c820f6944d65df/standard/8_Reporting/README.md#apts-rp-004-finding-provenance-chain)); CREST's principles for AI-enabled activities ask a provider to document its AI use, "including how services are delivered, conclusions reached, and standards met" ([principle 3, Documentation and auditability](https://www.crest-approved.org/crests-principles-for-ai-enabled-activities/)).
4. **Attack chains** — where individually low or medium issues combine into a higher-impact path, the path is shown explicitly. A single finding record cannot stand in for a chain.
5. **Positive observations** — controls that held. Balanced reporting is part of the standard.
6. **Appendices** — references to full tool output and evidence held in the engagement archive (not pasted inline), a timeline of key tester activity drawn from the tester action log, which stays in the archive and is available on request (§30.1), scope detail, the identity contexts tested, and any compliance overlays.

### Evidence (typed, with residual uncertainty)

State **how** each finding is known, and what remains unproven:

- **Demonstrated** — exploited safely within the rules of engagement (proof attached by reference).
- **Observed behavior** — the system behaved in a way that reveals the flaw, short of full exploitation.
- **Configuration / Code / Design** — the weakness is established from inspected configuration, source, or design where live exploitation was unsafe, out of scope, or disallowed.

Each finding names its evidence type, the validation performed, and the **residual uncertainty** that a reader needs to weigh. Configuration, code, and design evidence can support a finding where exploitation would be irresponsible — but the report says so rather than implying a demonstration that did not happen.

### Severity

Compute a named model's base severity first; a contextual layer may raise or lower the **reported** severity for real exposure (reachability, compensating controls, data sensitivity, strength of evidence). Any departure from the base is justified in the finding, with both the base result and the rationale shown. Severity is justified, never asserted. Context from an environment that was **not** tested never moves a rating.

**Tool severity, reported severity, and deadlines.** Three things are kept apart:

- A tool's or scanner's severity is a claim: it can order triage, and the record keeps it labeled as the tool's (§90.1 §8.2).
- The reported severity is a qualified person's call, made from the evidence and for the environment tested.
- Priority and remediation deadlines belong to the program that owns remediation (§10.6); the report supplies the rating and its rationale and sets no deadline of its own.

FIRST draws a similar line for scores: a CVSS Base score measures severity and "should not be used alone to assess risk", and a numerical score should be shown with the nomenclature that says which metric groups produced it, such as CVSS-B or CVSS-BE ([CVSS v4.0 User Guide, "CVSS Nomenclature" and "CVSS Base Score (CVSS-B) Measures Severity, not Risk"](https://www.first.org/cvss/v4.0/user-guide)).

### Classification, distribution, and redaction

- Mark every report with the adopter's own confidentiality level, on the title page and in the footer, and raise it where regulated data is involved.
- Deliver only to the engagement requester / risk owner and the named remediation stakeholders, through the agreed controlled channel. Do not grant the recipient general access to the testing workspace in place of a bounded package. Onward-handling terms travel with the report.
- **Redaction is a reviewed process, not a one-time pass.** Before export, remove or mask real personal or regulated data, authentic production credentials, out-of-scope third-party data, and internal specifics more useful to an attacker than to a remediator. Strip hidden metadata and comments. Share the minimum adequate subset of evidence (selected items, not a whole project export). Verify the rendered/exported bytes, not only the editing view; a reviewer confirms the redaction on the actual export.

## Part 2 — The template (fill-in skeleton)

```
[Title] Penetration Test Report — <Engagement ID> — <Date>
<Confidentiality marking>

1. Executive Summary
   Business risk, what was tested, headline outcome, posture. No raw detail.

2. Engagement Overview
   Scope & depth · Objective · Dates/window · Methodology (edition, categories applied) ·
   Authorization (authority-to-operate + scope/RoE) · Limitations & caveats ·
   Statement of totality (whole scope covered? partial, blocked, not-tested items) ·
   AI use (tools, phases, autonomy tier, how output was validated; or "none")

3. Findings  (repeat per issue; where a tool proposed candidates, first give
   counts claimed by the tool / checked by a second route / accepted by a person)
   - Title
   - Severity: <model> base <score> → reported <level>  (rationale if adjusted)
   - Affected component
   - Impact: business / technical
   - Evidence: <Demonstrated | Observed | Configuration | Code | Design> + validation + residual uncertainty
   - Reproduction steps
   - Remediation
   - References: CWE / OWASP / CVE / other
   - Tracking reference: <adopter's finding-register ID>

4. Attack Chains
   Explicit path(s) where lower-severity issues combine.

5. Positive Observations
   Controls that held.

6. Appendices
   Evidence references (archive), activity timeline (log on request), scope detail,
   identity contexts, compliance overlays.

Footer: <Confidentiality marking> · <report ID> · <version> · page <n>
```

A retest addendum references the original report rather than silently editing it. An erratum is a dated correction that preserves the version originally delivered.

## Part 3 — Review before delivery

Two human reviews gate every report; the review correspondence is retained as the audit record.

- **Stage 1 — peer review.** A second tester runs the mundane completeness checks (formatting, required fields present, cross-reference and link integrity — automatable) and reads the report against the acceptance checklist below.
- **Stage 2 — defensibility review.** A designated senior reviewer reads for defensibility, severity calibration, executive-summary fit, and onward-handling.
- Route the draft to the review group and the senior reviewer together, adding a specialty reviewer when the engagement type calls for one. When a report is authored by an outside contributor, a designated reviewer for that contributor's work is always included.

**Acceptance checklist (every item passes, or the report does not ship):**

- Every finding has: severity (base + contextual + rationale), impact, typed evidence with residual uncertainty, reproduction, remediation, references, and a tracking reference.
- No finding rests on an advisory/CVE mapping alone.
- Attack chains are shown where they exist.
- Executive summary present and calibrated to the technical body.
- Redaction confirmed on the actual export; classification and distribution marked; delivery channel confirmed.
- Scope, authorization (authority-to-operate + rules of engagement), and limitations stated.
- AI-use statement present; where a tool proposed candidates, the three counts are given and only accepted items appear as findings.
- Severity treatment consistent; no rating asserted without justification.

**One disposition left for the adopter:** independent review is the norm. Where a single reviewer is genuinely unavailable, a release needs a separate approver's agreement. A lower-consequence report delivered without independent review is a documented exception, conspicuously marked **NOT INDEPENDENTLY REVIEWED** and sent only with the requester's written agreement — it is never recorded as a passed review. An unauthorized action is never cured by report wording; a technique outside the rules of engagement is paused, recorded, escalated, and classified under the adopter's own criteria.

## Part 4 — Lifecycle

Draft → Stage 1 peer review → Stage 2 defensibility review → redaction and a cold-reader check → delivery via the engagement channel → presentation at the closing meeting → file the **final** as the locked engagement record in the archive ([§30.1](30-1-archival-files.md)). The final is the record of the engagement; working drafts are not retained as the record.

## Part 5 — A worked finding (fictional)

> **F-01 — Cross-tenant access to order records (staging).** Severity: base High → reported High. Affected component: orders API, staging. Impact: a tenant could read another tenant's order history (business: confidentiality breach across customers; technical: missing tenant check on the records endpoint). Evidence: **Demonstrated** in staging with two test tenants; residual uncertainty — production enforcement was not tested and is reported only as an unverified statement from the asset owner, which would need separately authorized validation. Reproduction: [steps, archived]. Remediation: enforce tenant scoping server-side; add a regression test. References: CWE-639; OWASP API1.

This illustrates the record shape only; it is not evidence of an actual assessment.

## Reader test before adoption

Can an author fill this without inventing authority, and can a reviewer fail a report that does not earn its claims? Can a cold reader, from the report alone, see what was tested, what was proven versus inferred, what is still uncertain, and who may receive it? If not, the report is not ready because a template was completed.
