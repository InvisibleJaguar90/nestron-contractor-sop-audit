# Task 12 — Most Frequent Knowledge Gaps

**Source:** Aggregated from 43 knowledge_gap findings across 30 transcripts. Supplemented by gap patterns embedded in pain_point and engineering_dependency categories.
**Note:** The 43 formal knowledge_gap findings undercount the real gap surface. Many gaps appear as pain_points (things that went wrong because the information was absent) and engineering_dependencies (technical prerequisites that turned out to be unknown). This document synthesizes across all three categories where relevant.

---

## Summary Table

| Rank | Knowledge Gap | Category Basis | Impact Cluster |
|------|--------------|----------------|----------------|
| 1 | County permitting requirements for unit configuration | permitting_uncertainty | permitting_county_unknown |
| 2 | Actual utility run distances for cost estimation | knowledge_gap | sewer_utility_extension |
| 3 | Site utility configuration (septic vs. municipal sewer) | knowledge_gap | sewer_utility_extension |
| 4 | Electrical service size required (amps) before contractor engagement | engineering_dependency | engineering_specs_missing |
| 5 | Foundation type and soil/flood requirements | engineering_dependency | engineering_specs_missing |
| 6 | What site prep actually includes (scope definition) | knowledge_gap | site_prep_scope_definition |
| 7 | Real all-in cost before client commitment | pricing_issue / knowledge_gap | pricing_communication_gap |
| 8 | What contractors need to provide a quote | knowledge_gap | contractor_readiness_unprepared |
| 9 | R-value and insulation specification (county-specific) | knowledge_gap | reference_system_gap |
| 10 | Production timeline and what triggers it | knowledge_gap | deposit_production_process |
| 11 | Whether Florida was anomalous vs. a reliable baseline | root_cause | multiple clusters |

---

## Gap Detail

### 1. County Permitting Requirements for Unit Configuration
**Category:** permitting_uncertainty | **Scope:** 26 transcripts (63%)

**The gap:** Before any site-specific permitting research was done, the team did not know:
- Minimum habitable square footage for the client's county
- Whether the client's land was zoned residential or commercial
- Setback requirements that would determine unit placement
- Whether the county treated the unit as a manufactured home, an ADU, or another structure classification

**Why it matters:** Permitting requirements directly determine whether a sale can proceed, what configuration is legal, and what the foundation and structural requirements will be. Discovering a county violation mid-process (as with Himani) can kill a sale that was weeks in the making.

**When it was discovered:** Reactively — typically when a client or Choco asked a county-specific question during a call. No systematic pre-sale screen existed.

**Confirmed example:** Himani's 144 sq ft unit with bath and kitchen was not legal in her county (220 sq ft minimum). This was discovered in conversation, not from a pre-sale checklist.

---

### 2. Actual Utility Run Distances for Cost Estimation
**Category:** knowledge_gap | **Scope:** 18 transcripts (44%)

**The gap:** The team gave utility extension cost estimates without knowing the actual distance from the property's utility connection point to the planned unit placement location. Distance is the primary cost driver for trenching, pipe run, and electrical conduit — yet it was consistently unknown at the point of estimate.

**Why it matters:** A 50-foot run and a 300-foot run are not in the same cost category. Quoting the same flat figure for both creates the pricing shock pattern.

**Confirmed example:** Augustine was quoted $4,000 for utility extension before anyone knew his utility run distance was 250–300 feet. Augustine himself flagged that the $4,000 figure was probably too low. No one on the team had confirmed distance before quoting.

**What is needed:** A site data collection step — before any estimate is given — that captures utility connection point location and distance to unit placement.

---

### 3. Site Utility Configuration (Septic vs. Municipal Sewer)
**Category:** knowledge_gap | **Scope:** 18 transcripts (44%)

**The gap:** The team did not systematically collect whether a client's property used municipal sewer or a private septic system. This distinction affects:
- What type of connection is required
- Whether a septic system needs to be installed, expanded, or inspected
- The regulatory requirements that apply
- The contractor specialty needed (plumber vs. septic specialist)

**Why it matters:** Septic installation or upgrade is a major cost and permitting event that cannot be estimated without knowing the site's current configuration.

**Confirmed example:** Gabriel's site had an unresolved septic question from the start. Robert was waiting on the client for a response. No systematic follow-up protocol existed.

**What is needed:** Septic vs. municipal sewer status must be a required intake field before any site prep discussion or estimate.

---

### 4. Electrical Service Size Required (Amps) Before Contractor Engagement
**Category:** engineering_dependency | **Scope:** 20 transcripts (49%)

**The gap:** Electrical contractors cannot provide a service connection quote without knowing the amp service size the unit requires. This was not collected before contractor outreach began for Augustine. It was confirmed at 200A on January 12 — after weeks of outreach had already been attempted.

**Why it matters:** Without amp service size, an electrical contractor cannot assess whether the existing utility infrastructure can support the unit or what upgrade work is required. This is a hard blocker for electrical quotes.

**Confirmed fact:** Amp service size (200A for Augustine) was confirmed January 12 — a required data point that should have been collected before the first contractor call.

**What is needed:** Amp service size must be part of a pre-contractor technical brief, confirmed from Nestron's engineering team before any electrical contractor is contacted.

---

### 5. Foundation Type and Soil/Flood Requirements
**Category:** engineering_dependency | **Scope:** 20 transcripts (49%)

**The gap:** The team did not systematically collect site conditions that determine foundation type. Key unknowns at engagement:
- Flood history (FEMA zone, historical flooding)
- Soil bearing capacity
- Slope or grade
- Whether a patio or platform would be attached (which changes the pier foundation perimeter)

**Why it matters:** Foundation type is a primary cost driver. Pier vs. slab vs. pile foundation each carry different costs and have different regulatory requirements. A client with a 30-year flood history (like Augustine) needs a pile/pier foundation — but this requirement was known from the client's own disclosure, not from a systematic intake.

**Confirmed example:** Augustine's site had flooded twice in 30 years. He required a pier/pile foundation as a result. The team knew this from Augustine's own statement, not from a site intake process. Contractor quotes for pier specification (diameter, depth, code requirements) could not be answered by Robert in Feb 12 discussion — the information had not been engineered yet.

---

### 6. What Site Prep Actually Includes (Scope Definition)
**Category:** knowledge_gap | **Scope:** 4 transcripts directly (10%), embedded in 14+ transcripts indirectly

**The gap:** "Site prep" was not formally defined. Different team members understood it to mean different things. Andrew understood it as electrical only. The actual scope — electrical, sewer, water, foundation, crane, and permitting — was not documented anywhere the team consistently referenced.

**Why it matters:** A team member who believes "site prep" means electrical will contact only electrical contractors. The result is incomplete quotes, misleading client estimates, and project delays when the full scope is later discovered.

**Confirmed (verbatim):** Andrew Bushnell confirmed Jan 23 that he had contacted only electrical contractors "because he had understood site prep as electrical only."

**What is needed:** A written, team-wide definition of site prep scope — including all utilities, foundation, crane, and permitting — that is used consistently in all client communications and contractor briefs.

---

### 7. Real All-In Cost Before Client Commitment
**Category:** pricing_issue / knowledge_gap | **Scope:** 17 transcripts (41%)

**The gap:** No reliable all-in cost figure existed at the point of client engagement. The team knew the unit base price and could estimate shipping, but site prep, utility extension, foundation, permitting, and crane costs were all estimates of varying quality — some based on online research, some on informal conversations, none on confirmed contractor quotes.

**Why it matters:** Clients make purchase decisions based on total cost. Presenting a base price without reliable all-in context sets up the pricing shock pattern.

**Confirmed figures in use (all informal at time of use):**
- Site prep: $5,000–$10,000 (Rob's verbal estimate — unconfirmed)
- Power and water hookup: $2,000–$3,000 (Choco estimate — explicitly flagged as unconfirmable)
- Foundation (pier): $3,000–$5,000 (Robert citing online research)
- Crane: $1,500–$2,000 (Robert informal estimate)

**What is needed:** A range-based all-in cost model with honest uncertainty bands, based on confirmed regional quotes rather than informal estimates.

---

### 8. What Contractors Need to Provide a Quote
**Category:** knowledge_gap | **Scope:** 14 transcripts (34%)

**The gap:** The team did not know, at the start of contractor engagement, what information contractors required in order to respond with a quote. They learned contractor requirements through the engagement itself — which meant each new project started from the same uninformed baseline.

**Why it matters:** Arriving at a contractor conversation without required inputs wastes everyone's time, damages credibility, and can result in the contractor declining to quote.

**Confirmed (verbatim):** Contractors told the team "you guys are not ready" and "you guys need everything." This feedback should have generated a documented contractor brief — but there is no evidence in the transcripts that it did.

**Minimum contractor inputs (derived from transcript evidence):**
- Electrical: amp service size, site address, utility distance
- Foundation: soil condition, flood history, planned load (unit + patio), pier depth/diameter requirements (county code)
- Sewer/water: municipal vs. septic, distance from utility to unit placement
- Crane: unit weight/dimensions, site access constraints, placement height requirements

---

### 9. R-Value and Insulation Specification (County-Specific)
**Category:** knowledge_gap | **Scope:** reference_system_gap cluster (11 transcripts)

**The gap:** Nestron does not have a standard R-value for insulation. Insulation specification is determined by each county's energy code requirements. This means the team cannot give a standard answer to client questions about insulation until the county-specific requirement is confirmed.

**Confirmed (verbatim):** Choco confirmed that Nestron builds to each county's specific requirements — no standard R-value exists.

**Why it matters:** This is a recurring client question (particularly for clients in cold climates or energy-code-conscious regions). The inability to give a standard answer signals uncertainty and reduces buyer confidence.

**What is needed:** A county lookup process or disclosure statement that sets client expectations on how insulation spec is determined.

---

### 10. Production Timeline and What Triggers It
**Category:** knowledge_gap | **Scope:** 16 transcripts (39%)

**The gap:** Clients were not consistently informed of the production timeline, what triggers production start, and what the first-batch vs. subsequent-batch timelines meant for their specific order. The 6-month production timeline for first-batch orders was known internally but not systematically communicated.

**Why it matters:** A client who expects delivery in 2–3 months and learns it is 6 months post-deposit will feel misled. This gap directly affects the willingness to place a deposit.

**What is needed:** A standard timeline disclosure that specifies: when production begins (after deposit), what the first-batch timeline is, and what factors could extend it.

---

### 11. Whether Florida Was Anomalous vs. a Reliable Baseline
**Category:** root_cause | **Scope:** confirmed statement in Feb 2026 transcripts

**The gap:** The team's operational confidence in site prep coordination was built on Florida experience. Florida's permitting environment, contractor availability, and site conditions were atypically smooth. The team did not recognize this as an outlier until months of difficulty with non-Florida projects made the contrast explicit.

**Confirmed (verbatim from Feb 2026 transcripts):** "We were very lucky that Florida was working out so perfectly for us, but apparently it's not the same for other states."

**Why it matters:** Operating assumptions built on Florida created false confidence in the team's ability to coordinate site prep elsewhere. The informal estimates, the contractor engagement approach, and the permitting assumption were all anchored to a non-representative data point.

**What is needed:** Florida should be treated as a case study, not a template. Site prep coordination processes should be designed for the hard cases, not the easy ones.

---

## Structural Observation

The 11 knowledge gaps above share a common feature: **they were all discoverable before client engagement if a standardized intake process existed.** None of these gaps required unusual expertise or external research to identify — they required asking the right questions at the right time.

The root cause across almost all of these gaps is the same: **no intake form, no pre-engagement checklist, and no documented contractor brief.** The team's knowledge of what it did not know grew through painful discovery rather than systematic capture.

---

*Phase 5 synthesis document. Derived from aggregated Phase 4 data. No new transcript reads were performed.*
*Next: Task 13 — Most Common Contractor Objections*
