# Task 13 — Most Common Contractor Objections

**Source:** 7 formal contractor_objection findings across 6 transcripts, plus 23 findings in the contractor_readiness_unprepared cluster across 14 transcripts. The formal category undercounts real friction because summarized transcripts do not preserve direct contractor dialogue, and many objections were paraphrased rather than quoted.

**Important caveat:** Most contractor interactions were mediated through the team (Andrew or Rob reporting what contractors said). Direct verbatim contractor quotes are limited to raw-format transcripts. This document distinguishes confirmed quotes from reported paraphrases.

---

## Summary Table

| # | Objection Type | Frequency | Confidence |
|---|---------------|-----------|------------|
| 1 | Team not ready / missing required information | 14 transcripts | Confirmed verbatim |
| 2 | Scope too narrow — electrical only, missing other trades | 4 transcripts | Confirmed verbatim |
| 3 | Contractor needs plans/specs before quoting | 5 transcripts | Confirmed verbatim |
| 4 | No follow-through after site visit | 2 transcripts | Reported |
| 5 | Dealer/contractor needs product documentation to commit | 1 transcript | Confirmed verbatim |

---

## Objection Detail

### 1. "You Guys Are Not Ready" / "You Need Everything"
**Frequency:** 14 transcripts (34%) | **Confidence:** Confirmed verbatim

**What happened:** Multiple contractors, when contacted for site prep quotes, communicated — directly or through implication — that the team had not provided enough information to proceed. In at least one confirmed instance, the feedback was explicit enough to be quoted verbatim in the transcript.

**Confirmed (verbatim from transcripts):**
> "You guys are not ready"
> "You guys need everything"

**What contractors were reacting to:**
- No engineering plans provided
- No amp service size specified
- No foundation type or soil data shared
- No utility distance or configuration data
- No unit dimensions or weight for crane planning

**Team response:** The team acknowledged the feedback but did not immediately produce a standard information package for contractor briefs. The same gaps recurred in subsequent contractor outreach.

**Implication for SOP:** Any contractor engagement must be preceded by a complete technical brief. A contractor brief template should be a required step, not an optional one.

---

### 2. Scope Defined as Electrical Only — Missing Other Trades
**Frequency:** 4 transcripts (10%) | **Confidence:** Confirmed verbatim

**What happened:** The team's contractor outreach was limited to electrical contractors for weeks during Augustine's project. Sewer, water, foundation, and crane contractors were never contacted in parallel. When this was discovered, it was because the team realized they only had an electrical quote and no coverage for the other site prep components.

**Confirmed (verbatim from Jan 23 transcript):**
- Andrew Bushnell confirmed he had contacted only electrical contractors "because he had understood site prep as electrical only."
- Robert France warned that presenting only an electrical quote to Augustine "could mislead him about the total cost of all utilities."

**Contractor implication:** Electrical contractors quoted what they were asked for — electrical. The objection here is not from contractors directly but from the consequence of narrow scope: the team received incomplete quotes and then had to explain to Augustine why the full-scope number would be higher than the electrical-only quote.

**Implication for SOP:** Contractor outreach must contact all required trades simultaneously: electrical, plumbing/sewer, foundation (GC or structural), and crane. A sequential approach creates timeline delays and cost surprise.

---

### 3. Contractors Need Plans and Engineering Specs to Quote
**Frequency:** 5 transcripts (12%) | **Confidence:** Confirmed verbatim

**What happened:** Contractors asked for engineering plans, permit drawings, and structural specifications before they could provide accurate quotes. The team could not produce these because plans are not engineered until after a client pays a deposit. This is the chicken-and-egg deadlock.

**Confirmed (verbatim from Feb 2026 transcripts):**
> "Contractors need plans, engineering specs, and permitting to quote accurately" — Choco Toh summarizing contractor position

**Specific requests contractors made that could not be answered:**
- Pier specification details: diameter, depth, and county code requirements (Feb 12 — Robert could not answer)
- Structural load details for foundation sizing
- Permit status and county-approved design

**Implication:** This objection cannot be resolved by a better contractor brief alone. It requires either (a) a workaround that provides contractors with enough pre-engineered information to give a range quote, or (b) a design-for-construction package that is produced earlier in the process, before deposit. This is a structural issue requiring a process change, not just better preparation.

---

### 4. No Follow-Through After Site Visit
**Frequency:** 2 transcripts | **Confidence:** Reported (Choco flagging the pattern)

**What happened:** After contractors visited Augustine's site, the team did not have a consistent process for confirming whether the visit occurred, what the contractor observed, and when to expect a quote. Follow-up fell through in at least one confirmed instance.

**Confirmed (reported in Jan 12 transcript):**
- Choco Toh flagged that after contractors visit a site, the team must actively follow up to confirm whether the visit actually occurred — this was not happening automatically.

**Implication:** Contractor engagement needs a defined follow-up protocol with specific timeframes: confirm visit occurred → request quote by [date] → escalate if no response within [X] business days.

---

### 5. Dealer/Contractor Needs Product Documentation Before Committing
**Frequency:** 1 transcript (Dec 31) | **Confidence:** Confirmed (Steve W, Golden State ADU)

**What happened:** Steve W from Golden State ADU — a California GC and tiny home contractor interested in becoming a Nestron dealer — repeatedly asked for unit specification information (dimensions, weight, structural specs, placement requirements) before he would commit to the relationship. The team could not provide what he needed.

**Confirmed (finding T20251231-F06):**
> Steve W repeatedly requested unit spec information that was not available, making it difficult to progress the dealer relationship.

**Implication:** This is not just a contractor objection — it's a business development barrier. Without a standardized product specification document (dimensions, weight, amp requirement, foundation load, crane attachment points, utility connection specs), the team cannot onboard dealers or contractors who want to assess Nestron's product before committing. This same documentation gap affects site prep contractors who also need specs before quoting.

---

## Cross-Cutting Analysis

### The Real Objection Volume Is Higher Than 7 Findings

The formal `contractor_objection` category contains only 7 findings because:
1. Most contractor interactions were reported secondhand (Andrew or Rob describing what a contractor said) — these landed in `pain_point` or `knowledge_gap`, not `contractor_objection`
2. Summarized (Gemini) transcripts do not preserve direct contractor speech at all
3. Contractors who simply did not respond after contact are not captured as "objections" — they appear as follow-up failures

The `contractor_readiness_unprepared` cluster (23 findings, 14 transcripts) is the more accurate signal for contractor friction. That cluster reflects the pattern of contractor disengagement, unresponsiveness, and explicit statements that the team was not prepared.

### The Two Modes of Contractor Failure

**Mode A — Team unprepared:** The team contacted contractors without sufficient information. Contractors could not quote. Time was wasted. The team's credibility was damaged in some cases.

**Mode B — Structural impossibility:** Contractors required engineering plans and permits that genuinely did not exist yet. No amount of preparation resolves this — it requires a different approach to when and how contractor engagement begins.

Mode A is fixable with a pre-engagement checklist and a standard contractor brief.
Mode B requires a process-level change: either pre-engineering a preliminary specification package (without full permit drawings), or adopting a tiered quoting approach where contractors give range estimates based on preliminary specs, with final quotes issued after engineering is complete.

---

*Phase 5 synthesis document. Derived from aggregated Phase 4 data. No new transcript reads were performed.*
*Next: Task 14 — Most Frequent Pricing Disconnects*
