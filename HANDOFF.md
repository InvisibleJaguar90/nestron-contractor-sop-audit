# HANDOFF.md

# Nestron Contractor SOP — Project Handoff

**Date:** 2026-02-26
**Phases complete:** 1–5 + Reasoning Layer (Tasks 16–17)
**Additional output:** Team report, slide deck (session 2), contractor requirements framework, SOP critical upgrades (session 3)
**Next phase:** 6 — remaining artifacts (Tasks 18–22)

---

## 1. Project Purpose

This is a one-time operational intelligence audit. The goal is to analyze 41 internal Gemini meeting transcripts (Nov 2025–Feb 2026) to identify the systemic failures in Nestron's site prep coordination process — then produce structured artifacts that redesign how that process works.

This is not a transcript summarizer. The output must be usable by coordinators immediately.

The 7 target artifacts are:
1. Site Prep SOP v2
2. Contractor Coordination Playbook
3. Pre-Call Checklist
4. Engineering Spec Requirements List
5. Escalation Matrix
6. Pricing Benchmark Framework
7. Data-Derived Decision Tree

---

## 2. Current Scope

**Input corpus:** 41 transcripts across two formats:
- **Raw** — `### HH:MM:SS` timestamp markers with `**Speaker:** text` dialogue
- **Summarized** — Gemini-generated bullet points with `### Summary`, `### Details`, and `### Suggested next steps` sections

**Participants:** Robert France (Rob), Andrew Bushnell (Andrew), Choco Toh (Choco)

**Date range:** 2025-11-17 to 2026-02-24

**Findings extracted:** 317 structured records across 8 categories

---

## 3. What Has Been Decided

### Schema (Phase 2)
The extraction schema is defined and stable in `/schema/extraction-schema.json`. Eight categories:
- `pain_point` — friction, things that went wrong
- `root_cause` — underlying causes (not symptoms)
- `knowledge_gap` — information missing at time of action
- `engineering_dependency` — technical prerequisites absent or unclear
- `pricing_issue` — cost surprises, quote misalignment
- `permitting_uncertainty` — unknown county/regulatory requirements
- `contractor_objection` — explicit pushback from contractors
- `proposed_fix` — suggested solutions, SOP ideas

**`severity` is not a schema field.** Ranking is reserved for the aggregation layer, not extraction. This was a deliberate discipline decision to avoid pre-imposing weights before the data was seen.

### Extraction (Phase 3)
All 41 transcripts have been extracted. One JSON file per transcript in `/extracted/`. 317 findings total. Zero JSON parse errors. Zero schema violations after a corrective pass (the November batch initially used two non-schema categories — `coordination_process` and `client_readiness` — which were remapped to valid values).

`verbatim_quote` is populated for raw-format transcripts only. Summarized transcripts have `verbatim_quote: ""` throughout because Gemini bullet prose is not speaker speech.

### Aggregation (Phase 4)
All 317 findings have been aggregated and clustered. Results are in `/aggregated/aggregation_summary.json`. The 12 systemic clusters are ranked by transcript breadth (how many of 41 transcripts each pattern appeared in).

---

## 4. What the Data Shows (Phase 4 Results)

### Top 12 Systemic Issue Clusters

Ranked by number of transcripts where the issue appeared:

| Rank | Cluster | Findings | Transcripts | % of Corpus |
|---|---|---|---|---|
| 1 | Permitting / county unknowns | 72 | 26 | 63% |
| 2 | Quotes higher than expected | 67 | 26 | 63% |
| 3 | Engineering specs missing before contractor calls | 41 | 20 | 49% |
| 4 | Sewer / utility extension complexity | 37 | 18 | 44% |
| 5 | Base-price vs all-in pricing gap | 34 | 17 | 41% |
| 6 | Deposit-to-production process confusion | 28 | 16 | 39% |
| 7 | Team unprepared entering contractor calls | 23 | 14 | 34% |
| 8 | No regional contractor network | 18 | 12 | 29% |
| 9 | Reference client system gap | 21 | 11 | 27% |
| 10 | Site prep scope never defined (electrical vs all utilities) | 9 | 4 | 10% |
| 11 | Chicken-and-egg: quotes require plans; plans require deposit | 5 | 5 | 12% |
| 12 | SOP / process fixes proposed | 17 | 13 | 32% |

### Category Distribution (317 total findings)

| Category | Count | % |
|---|---|---|
| pain_point | 96 | 30% |
| proposed_fix | 64 | 20% |
| knowledge_gap | 43 | 14% |
| pricing_issue | 38 | 12% |
| permitting_uncertainty | 27 | 9% |
| engineering_dependency | 25 | 8% |
| root_cause | 17 | 5% |
| contractor_objection | 7 | 2% |

### Key Client Contexts

| Client | Findings | Transcripts |
|---|---|---|
| general (systemic) | 126 | 29 (70%) |
| Augustine | 90 | 25 (61%) |
| Dennis | 33 | 16 (39%) |

**Augustine is the primary case study.** The arc of Augustine's site prep (Nov 2025–Feb 2026) contains virtually every systemic failure in concentrated form: pricing shock, electrical-only scope confusion, missing plans, unresponsive contractors, county permitting unknown, deposit/production confusion, scope escalation, client demanding site plans before payment.

### Confirmed Facts That Must Anchor the Artifacts

These were stated explicitly in transcripts and must not be softened or generalized away:

1. Rob told clients site prep would cost **$5,000–$10,000**. The first real quote for Augustine's project was **$44,000**.
2. Contractors told the team: **"you guys are not ready"** and **"you guys need everything."**
3. All contractor outreach for Augustine was **electrical-only for weeks** — no sewer, water, or foundation quotes were sought in parallel.
4. **Electrical service size (amps)** is required before any contractor can provide an estimate. It was not collected until January 12.
5. Florida's smooth experience **created a false baseline**. The team explicitly acknowledged this in February: *"We were very lucky that Florida was working out so perfectly for us, but apparently it's not the same for other states."*
6. The chicken-and-egg problem is real and structural: contractors need plans to quote; plans begin only after client pays a deposit; clients expect quotes before paying a deposit.
7. The team internally called the gap between unit price and all-in cost **"the other 30 grand"** — and acknowledged it was not being communicated clearly to clients.
8. Past dealer program failures were directly traced to dealers being unable to handle local site services — they had to return to Nestron for help.

---

## 5. Key Assumptions

These were operating assumptions during extraction and aggregation. They should be validated before producing final artifacts:

- **Transcripts are representative.** The 41 transcripts are assumed to cover the active client and site prep conversations during this period. If major discussions happened outside these calls, they are not represented.
- **Augustine's experience is systemic, not an anomaly.** The volume of Augustine-related findings (90 across 25 transcripts, 61% of corpus) was treated as evidence of a systemic pattern, not a one-off difficult client.
- **Proposed fixes are not yet implemented.** Items logged as `proposed_fix` (64 findings) are assumed to be proposals only. Whether any have since been adopted is unknown.
- **The corpus is complete.** Phases 1–4 treated the 41 files as the full dataset. The PRD anticipated 50–100 transcripts; we have 41. No additional transcripts are expected unless the user indicates otherwise.
- **Subcategory labels are emergent and imperfect.** Agents generated verbose subcategory labels that do not always match across transcripts. The semantic clustering in Phase 4 used keyword matching to compensate. Some cluster boundaries may be loose.

---

## 6. Open Questions and Unknowns

### Process unknowns
- Has any proposed fix already been implemented since these transcripts were recorded? (e.g., has a GC network been started? Has a pre-call checklist been drafted?) If so, those fixes should be marked "adopted" rather than "proposed."
- Is the 6-month production timeline (for first-batch orders) now understood by the full sales team, or is this still a knowledge gap in active conversations?
- Has the $5–10K site prep estimate been corrected in sales conversations? Or is it still being quoted?

### Data unknowns
- The two duplicate files (`2025-12-09` and `2025-12-15` each have two versions) were extracted separately. The summarized version and raw version of the same meeting produce overlapping findings. Phase 4 aggregation counted them both — this may slightly inflate finding counts for those dates.
- `contractor_objection` has only 7 findings across 6 transcripts. This likely undercounts the real scope of contractor pushback because: (a) many objections were paraphrased rather than quoted directly, and (b) the summarized transcripts do not preserve the direct contractor dialogue. Actual contractor friction is more accurately represented by the `contractor_readiness_unprepared` cluster (23 findings, 14 transcripts).
- The `chicken_and_egg` cluster (5 findings, 5 transcripts) is probably underrepresented — it was explicitly named as a structural problem by Choco Toh in one transcript, but the pattern is embedded across many findings in other clusters without being labeled as such.

### Strategic unknowns
- Whether structural recommendations (e.g., hire a US-based operations manager, shift site prep coordination off Rob's plate) are in scope for the final output. The PRD permits this under "Open Strategic Permission" but says outputs must still strengthen current team performance immediately.
- How the decision tree should handle cases where a client's county has no information available — the data shows this happens frequently but does not show a resolved protocol for it.

---

## 7. Known Risks

- **Over-reliance on Augustine as the template.** 90 of 317 findings come from one client's project. The artifacts should be validated against other client contexts (Dennis, Henry, Daniel, Francisco) to ensure they apply generally.
- **Proposed fixes conflict with each other.** The extracted corpus contains 64 `proposed_fix` findings. Some may be in tension. For example: "get all-utilities quotes in parallel from the start" conflicts with "wait for client deposit before initiating contractor outreach" (the chicken-and-egg constraint). The artifact generation phase must resolve these conflicts explicitly.
- **The schema may have missed some findings.** Extraction agents were instructed to discard findings that didn't fit the 8 categories. Content about sales cycle length, B2B vs B2C dynamics, or video production may contain embedded operational insights that were excluded. If artifacts feel thin in a particular area, that's the likely cause.
- **Category `root_cause` is thin** (17 findings, 5%). Root causes were the hardest to extract because participants rarely label them explicitly — they surface incidentally. Phase 5 synthesis will need to infer additional root causes from the aggregated pain points.

---

## 8. Completed Work — Session 2 (2026-02-26)

### Phase 5 — Insight Synthesis (Tasks 11–15) ✓ COMPLETE

All five synthesis documents written to `/synthesis/`. Derived from `aggregation_summary.json` — no transcript re-reads.

| Task | File | Content |
|---|---|---|
| 11 | `synthesis/11-top-recurring-failures.md` | 11 ranked failures with root causes and two causal chains |
| 12 | `synthesis/12-knowledge-gaps.md` | 11 gaps with discovery timing and required intake fixes |
| 13 | `synthesis/13-contractor-objections.md` | 5 objection types; Mode A (fixable) vs. Mode B (structural) distinction |
| 14 | `synthesis/14-pricing-disconnects.md` | 8 disconnects with stated vs. actual figures; 3 root causes |
| 15 | `synthesis/15-engineering-spec-deficiencies.md` | 8 deficiencies + consolidated 3-group intake checklist |

### Team Report and Slide Deck ✓ COMPLETE

| File | Description |
|---|---|
| `report.html` | Full audit report — all 5 synthesis sections, executive summary, confirmed facts appendix |
| `report.pdf` | Print-ready PDF generated via Chrome headless |
| `slides.html` | 27-slide all-in-one team briefing (A4 landscape) — supersedes prior 15-slide deck |
| `slides.pdf` | Print-ready PDF generated via Chrome headless |

**Slide deck design notes (session 3 rebuild):** Comprehensive all-in-one deck replacing the prior 15-slide version. Three color-coded sections: navy (audit findings, slides 1–11), teal (contractor requirements, slides 12–18), amber/orange (SOP changes, slides 19–27). Includes section break slides, gate rule callout boxes, blind spot callouts, failure coverage map, and implementation sequence. Internal audience only (Rob, Andrew, Choco).

### Reasoning Layer ✓ COMPLETE (Session 3)

Two new artifacts added to `/artifacts/`. These go beyond transcript-derived content and draw on external ADU/construction domain knowledge. Explicitly authorized.

| File | Description |
|---|---|
| `artifacts/16-contractor-requirements-framework.md` | Trade-by-trade contractor input requirements (electrical, plumbing/sewer/water, foundation, crane). Three-tier per trade: product specs Nestron must provide, site data to collect, jurisdiction/code to confirm. Cross-trade blind spots section covering 5 gaps that appeared in no transcript. |
| `artifacts/17-sop-critical-upgrades.md` | 5 structural SOP changes with gate rules. Each tied to specific audit finding counts. Includes failure coverage map (which changes address which failures) and implementation dependency sequence. |

### Operational Documents Still to Produce

These were identified in session 3 as required to implement the new SOP. None yet exist. A new Claude session should be able to draft these directly from the artifacts above.

| # | Document | Purpose | Source |
|---|---|---|---|
| 1 | Pre-Sales Intake Form | Filled by coordinator with client before any estimate | SOP Change 1 |
| 2 | All-In Cost Range Disclosure | Client signs before deposit; shows full project range | SOP Change 2 |
| 3 | Standardized Contractor Brief Template | Sent to all 4 trades simultaneously | SOP Change 3 |
| 4 | Pre-Deposit Preliminary Specification Package | One per unit model from Nestron engineering | SOP Change 4 |
| 5 | Regional Contractor Pre-Qualification Database | Living spreadsheet/CRM of pre-screened contractors | SOP Change 5 |

---

## 9. Immediate Next Steps

### Operational Documents (highest priority — unblocked now)

These can be drafted directly from `artifacts/16-contractor-requirements-framework.md` and `artifacts/17-sop-critical-upgrades.md`. No transcript re-reads required.

| Document | Key source section |
|---|---|
| Pre-Sales Intake Form | SOP Change 1 — form fields listed in full |
| All-In Cost Range Disclosure | SOP Change 2 — disclosure template provided |
| Standardized Contractor Brief Template | SOP Change 3 — brief fields listed in full |
| Pre-Deposit Specification Package | SOP Change 4 — package contents listed; requires engineering input |
| Contractor Pre-Qualification Database | SOP Change 5 — record fields listed in full |

### Phase 6 — Remaining Artifacts (Tasks 18–22)

Tasks 16 and 17 were completed as the Reasoning Layer (see above) with different scope than originally planned. Remaining tasks:

| Task | Artifact | Primary synthesis inputs |
|---|---|---|
| 18 | Pre-Call Checklist | `synthesis/12-knowledge-gaps.md`, `synthesis/15-engineering-spec-deficiencies.md`, `artifacts/16-contractor-requirements-framework.md` |
| 19 | Escalation Matrix | `synthesis/11-top-recurring-failures.md`, `synthesis/13-contractor-objections.md` |
| 20 | Engineering Question List | `synthesis/15-engineering-spec-deficiencies.md`, `artifacts/16-contractor-requirements-framework.md` |
| 21 | Pricing Benchmark Framework | `synthesis/14-pricing-disconnects.md` |
| 22 | Data-Derived Decision Tree | `synthesis/11-top-recurring-failures.md`, `synthesis/12-knowledge-gaps.md`, `synthesis/13-contractor-objections.md` |

Output directory: `/artifacts/` (exists)
Format: `.md` only

### File inputs available for Phase 6

- `/synthesis/11-top-recurring-failures.md` — primary input for SOP and decision tree
- `/synthesis/12-knowledge-gaps.md` — primary input for checklist and engineering list
- `/synthesis/13-contractor-objections.md` — primary input for playbook and escalation matrix
- `/synthesis/14-pricing-disconnects.md` — primary input for pricing framework
- `/synthesis/15-engineering-spec-deficiencies.md` — primary input for engineering question list
- `/aggregated/aggregation_summary.json` — available if cluster-level data needed
- `/aggregated/findings_all.json` — available for specific quote sourcing only

---

## 9. Conventions Established

- **No invented specificity.** All artifact claims must trace to at least one transcript finding.
- **Confidence must be labeled.** Confirmed facts, implied patterns, and uncertain inferences are not equivalent. Artifacts should clearly distinguish between what was stated and what was inferred.
- **No severity imposed during extraction.** Severity/priority rankings belong in Phase 5 and Phase 6, not in the raw data.
- **Subcategories are emergent.** Artifact section headings should reflect what the data showed, not pre-imposed categories.
- **Decision tree logic must emerge from the data.** No decision node should appear in the decision tree unless there is transcript evidence that the team faced that decision point and it produced different outcomes.
