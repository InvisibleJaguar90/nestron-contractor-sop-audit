# SOP Critical Upgrades
## Five Structural Changes to Eliminate the Top Recurring Failures

**Purpose:** This document proposes the minimum number of high-leverage SOP changes required to eliminate the systemic failures documented in the Phase 5 audit. Each change is tied directly to specific audit findings. Changes are structural — they modify the workflow in ways that make failures impossible or immediately visible, not cosmetic improvements that rely on individual discipline.

Every proposed change includes a **gate rule**: a hard stop in the process that cannot be bypassed. Gate rules are what separate structural fixes from aspirational guidelines.

**Audit evidence basis:** 317 findings across 41 transcripts (Nov 2025–Feb 2026). Finding counts and transcript breadth cited throughout.

---

## Change 1: Mandatory Pre-Sales Jurisdiction + Site Intake Form

### Problem This Solves

| Audit Cluster | Findings | Transcripts | % of Corpus |
|--------------|----------|-------------|-------------|
| permitting_county_unknown (#1) | 72 | 26 | 63% |
| engineering_specs_missing (#3) | 41 | 20 | 49% |
| sewer_utility_extension (#4) | 37 | 18 | 44% |
| contractor_readiness_unprepared (#7) | 23 | 14 | 34% |

**Root cause addressed:** The team was giving verbal site prep estimates ($5–10K, calibrated to Florida) before collecting any site-specific data. Himani's unit failed county minimum square footage requirements discovered post-sale. Augustine's 250–300 ft utility run was quoted at $4K before the run distance was measured. Amp service size was not collected until weeks after electrical contractor outreach began.

These were not individual mistakes — they were the predictable result of having no intake gate.

### What It Is

A structured intake form that must be completed before any site prep estimate or verbal price range is given to a client. The form takes 10–15 minutes to complete with the client on a call using publicly available tools (FEMA flood map, county assessor, Google Maps).

### Required Form Fields

**Client and property:**
- [ ] Client name and parcel address
- [ ] County and municipality (city or unincorporated county)
- [ ] APN (Assessor Parcel Number — from county assessor site)
- [ ] Zoning classification (R1, R2, RA, etc.)
- [ ] Lot size (sq ft)

**Utilities:**
- [ ] Municipal sewer or private septic? (ask directly; confirm on county records if uncertain)
- [ ] If septic: age, last pumped/inspected, known condition
- [ ] Estimated distance from main electrical panel to intended ADU placement (paced or measured)
- [ ] Estimated distance to water main or meter
- [ ] Estimated distance to sewer tap or septic tank
- [ ] Overhead utility lines within or near placement zone? Y/N

**Site conditions:**
- [ ] Flood zone designation (look up at msc.fema.gov — takes 2 minutes)
- [ ] Slope or uneven terrain at placement site? Y/N
- [ ] Crane access path from street: any gates, low clearances, soft ground? Y/N
- [ ] Planned attachments: porch, patio, platform? Y/N (if yes, get dimensions)
- [ ] Lot survey or plat available? Y/N

**Jurisdiction baseline:**
- [ ] State
- [ ] Minimum habitable square footage for ADU in this county (research required)
- [ ] Does the selected unit model meet this minimum?

### Gate Rule

> **No site prep estimate — verbal or written — may be provided to a client until the intake form is fully completed and reviewed by the coordinator.**

This gate directly prevents the Florida-calibrated $5–10K figure from being offered against unverified site conditions. If the form reveals complexity (long runs, septic, flood zone, constrained access), the estimate range expands accordingly before the client has anchored to a low number.

### Owner

Sales coordinator completes with client. Engineering lead reviews before any estimate is issued.

---

## Change 2: All-In Cost Disclosure Before Deposit

### Problem This Solves

| Audit Cluster | Findings | Transcripts | % of Corpus |
|--------------|----------|-------------|-------------|
| pricing_quotes_unexpected (#2) | 67 | 26 | 63% |
| pricing_communication_gap (#5) | 34 | 17 | 41% |

**Root cause addressed:** Rob told clients site prep was $5–10K. Augustine's first real quote was $44K. The team internally called it "the other 30 grand" (Jan 8 transcript). Base price emails were sent to clients who read them as all-in figures. When all-in reality was disclosed, clients began considering conventional construction. This pattern — base price communicated, true cost discovered later — appeared in 26 of 41 transcripts.

The fix is not better estimates. The fix is disclosing ranges honestly before commitment.

### What It Is

A mandatory all-in cost conversation that must occur before any deposit is accepted. The conversation uses a range, not a fixed number. Ranges may be wide — but the client must understand and sign off on the high end before proceeding.

### Required Disclosure Template

Use this structure in writing (email or document) before deposit:

```
NESTRON ADU — ESTIMATED ALL-IN COST RANGE

Unit base price:               $[X]
Site preparation (estimated):  $[Y,000] – $[Z,000]
  Includes: foundation, electrical, plumbing/sewer, water, crane
  Note: this range will narrow after site intake is complete
County permitting (estimated): $[A,000] – $[B,000]
  Note: varies by jurisdiction; research in progress

TOTAL PROJECT RANGE:           $[X+Y+A] – $[X+Z+B]

This range is based on initial site intake data. Final costs will be
confirmed after contractor quotes are received. Site preparation in
particular can vary significantly based on utility run distances,
soil conditions, and county requirements.

Client signature acknowledging range: _______________  Date: _______
```

### Gate Rule

> **No deposit may be accepted until the client has received and signed the all-in cost range disclosure in writing.**

This gate prevents the deposit-then-shock sequence documented across 26 transcripts. A signed disclosure does not eliminate sticker shock — it moves the moment of discovery to before commitment rather than after.

### Owner

Sales lead issues disclosure. Coordinator confirms signed copy is on file before processing deposit.

---

## Change 3: Trade-Complete Parallel Contractor Brief

### Problem This Solves

| Audit Cluster | Findings | Transcripts | % of Corpus |
|--------------|----------|-------------|-------------|
| contractor_readiness_unprepared (#7) | 23 | 14 | 34% |
| site_prep_scope_definition (#10) | 9 | 4 | 10% |
| sewer_utility_extension (#4) | 37 | 18 | 44% |

**Root cause addressed:** Andrew Bushnell contacted only electrical contractors "because he had understood site prep as electrical only." Robert warned that presenting only an electrical quote "could mislead him about the total cost of all utilities." Contractors were told "you guys are not ready" and "you guys need everything." Team entered calls without amp service size, foundation specs, utility distances, or crane access information.

Two failures compounded: scope was incomplete (one trade instead of four), and the brief within each trade was missing required inputs.

### What It Is

A standardized written brief, derived from the completed intake form (Change 1), delivered to all four trades simultaneously: electrical, plumbing/sewer/water, foundation, and crane. All four trades are contacted in the same week. No sequential hand-offs.

### Contractor Brief Template

```
NESTRON ADU INSTALLATION — CONTRACTOR QUOTE REQUEST

Project address: [address]
County / permit jurisdiction: [county, state]
Requested quote deadline: [date, 10 business days from send]

--- UNIT SPECIFICATIONS ---
Unit model: [model]
Unit dimensions: [L x W x H]
Unit weight (shipping): [lbs]
Foundation type: [pier/helical/slab — per county requirement]
Foundation anchor type: [per Nestron spec sheet — attached]
Amp service required: [amps]
Utility connection locations: [per Nestron spec sheet — attached]
Crane attachment points: [per Nestron spec sheet — attached]

--- SITE DATA ---
Municipal sewer or septic: [municipal / septic]
Distance, main panel to ADU: [__ ft]
Distance, water main to ADU: [__ ft]
Distance, sewer tap to ADU: [__ ft]
Septic condition (if applicable): [age, last pumped, reserve capacity]
Flood zone: [Zone X / Zone AE / other]
Site slope: [flat / mild / significant]
Crane access path: [description of path, any constraints]
Overhead utilities: [Y/N, description if yes]
Porch/patio planned: [Y/N, dimensions if yes]
Underground locate: [811 call placed — results attached or pending]

--- REQUESTED DELIVERABLES ---
- Itemized quote by line item (labor and materials separated)
- Any assumptions requiring clarification
- Identification of any items requiring engineering or permits beyond scope of this trade
- Availability window for site visit if needed

--- ATTACHMENTS ---
- Nestron unit spec sheet (product-level)
- Site photo(s)
- Lot plat or survey (if available)
```

### Gate Rule

> **No contractor call or email may be initiated until the brief is complete. All four trades receive the brief within the same calendar week.**

The sequential engagement pattern (electrical only, then other trades later) is the single largest contributor to the scope definition failures. The gate enforces parallelism at the process level.

### Owner

Coordinator assembles brief from intake form + Nestron spec sheet. Engineering lead approves before send. Coordinator sends to all four trades.

---

## Change 4: Pre-Deposit Preliminary Specification Package

### Problem This Solves

| Audit Cluster | Findings | Transcripts | % of Corpus |
|--------------|----------|-------------|-------------|
| chicken_and_egg (#11) | 5 | 5 | 12% |
| engineering_specs_missing (#3) | 41 | 20 | 49% |

**Root cause addressed:** Contractors asked for pier specs that required engineering. Engineering required a deposit. Clients were asked to deposit before they had contractor quotes to validate all-in cost. This is a structural deadlock: quotes require plans; plans require deposit; deposit requires confidence in all-in cost; confidence requires quotes.

The key insight from the audit: many of the "missing specs" are product-level facts — unit weight, anchor locations, crane attachment points — not site-specific engineering. These exist for every unit of a given model. They do not require a paid engineering package. They require Nestron to document them once per model.

### What It Is

A product-level specification package, created once per unit model by Nestron engineering, that can be shared with contractors and county AHJs before any client deposit is made. This is an internal Nestron investment, not a per-project deliverable.

### Package Contents (Per Unit Model)

- [ ] Unit exterior dimensions (shipping and installed, including any overhangs)
- [ ] Unit weight: shipping weight and estimated furnished weight
- [ ] Foundation anchor layout: bearing point locations, anchor diameter, embedment depth, bolt pattern
- [ ] Minimum soil bearing capacity requirement (psf)
- [ ] Electrical panel location (face, height), panel size, total load summary
- [ ] Utility connection locations: supply inlet, drain outlet, vent stack (dimensioned from corner)
- [ ] Crane attachment point locations (dimensioned from corner, connection type)
- [ ] Generic structural note sheet: material specs, connection types, code compliance basis
- [ ] County review note: "This package is for preliminary review only. Site-specific engineering drawings will be provided after permit application."

### Use Cases

1. **Preliminary contractor quotes** — Contractors can size piers, conduit, pipe, and crane equipment from product specs alone. They can provide budget ranges without full engineering. This breaks the deadlock.

2. **AHJ pre-application meeting** — Most counties allow a pre-application meeting to identify potential permitting issues before formal submission. A product spec package enables this meeting without a paid engineering package. Resolves the 72-finding permitting cluster upstream.

3. **Dealer support** — Dealers (like Steve W / Golden State ADU) repeatedly asked for unit documentation to commit to the Nestron network. This package fulfills that ask.

### Gate Rule

> **This package must exist for every Nestron unit model before that model is offered for sale. No client engagement may begin on a model without a complete spec package on file.**

This is a one-time engineering investment per model. It does not need to be repeated per client.

### Owner

Nestron engineering produces and maintains the spec package. Sales coordinator attaches to contractor brief (Change 3).

---

## Change 5: Regional Contractor Pre-Qualification Program

### Problem This Solves

| Audit Cluster | Findings | Transcripts | % of Corpus |
|--------------|----------|-------------|-------------|
| contractor_network_gap (#8) | 18 | 12 | 29% |
| reference_system_gap (#9) | 21 | 11 | 27% |

**Root cause addressed:** Every project began contractor sourcing from scratch. No prior relationships, no records of who was contacted, no notes on who performed well. The team had no reference clients to offer hesitant buyers. These two failures reinforced each other: without completed installs, there were no references; without references, converting hesitant clients was harder.

### What It Is

A lightweight, living database of pre-qualified contractors, built incrementally from each project engagement. Each completed or in-progress project adds records. A failed bid is still a useful record — it documents scope, geography, and pricing behavior.

### Database Structure (Per Record)

| Field | Notes |
|-------|-------|
| Contractor name | |
| Company name | |
| License number + state | Required for any engaged contractor |
| Trade | Electrical / Plumbing-Sewer / Foundation / Crane |
| Region (county, state) | Primary service area |
| ADU experience | Y/N; # of ADU projects if known |
| Nestron project history | Y/N; project address if completed |
| Quote behavior | Responsive Y/N; itemized Y/N; competitive Y/N |
| Site conditions handled | e.g., long runs, septic, flood zone, constrained access |
| Reference client available | Y/N; client name/contact if approved |
| Notes | Any issues, follow-up required, re-engage Y/N |

### Build Process

1. After contractor brief is sent (Change 3), log all contacted contractors in database — regardless of whether they respond.
2. After quotes received, add quote behavior notes.
3. After project completion, update with "Nestron project history: Y" and confirm whether client has agreed to serve as a reference.
4. Before starting contractor outreach on any new project, check database for the relevant county/trade.

### Reference Client Integration

Contractors who have completed a Nestron install can vouch for the installation process to hesitant new clients. The database connects these two functions: a record marked "Reference client available: Y" means both a contractor reference (for the trade) and a client reference (for sales). This addresses the reference_system_gap cluster (#9) without requiring a separate system.

### Gate Rule

> **Coordinator must query the database for relevant county and trade before beginning any new contractor search. All contacted contractors must be logged within 24 hours of first contact.**

The gate prevents the "sourcing from scratch" pattern. The logging requirement ensures the database grows from each project rather than being maintained only when convenient.

### Owner

Coordinator maintains database. Sales lead queries it during pre-sales calls for reference availability.

---

## Summary: Failure Coverage Map

This table shows which audit failures each SOP change addresses:

| Audit Cluster | Findings | Transcripts | Change 1 | Change 2 | Change 3 | Change 4 | Change 5 |
|--------------|----------|-------------|----------|----------|----------|----------|----------|
| permitting_county_unknown | 72 | 26 | PRIMARY | | | SECONDARY | |
| pricing_quotes_unexpected | 67 | 26 | SECONDARY | PRIMARY | | | |
| engineering_specs_missing | 41 | 20 | SECONDARY | | PRIMARY | PRIMARY | |
| sewer_utility_extension | 37 | 18 | PRIMARY | | SECONDARY | | |
| pricing_communication_gap | 34 | 17 | | PRIMARY | | | |
| deposit_production_process | 28 | 16 | | SECONDARY | | | |
| contractor_readiness_unprepared | 23 | 14 | SECONDARY | | PRIMARY | SECONDARY | |
| contractor_network_gap | 18 | 12 | | | | | PRIMARY |
| reference_system_gap | 21 | 11 | | | | | PRIMARY |
| site_prep_scope_definition | 9 | 4 | | | PRIMARY | | |
| chicken_and_egg | 5 | 5 | | | | PRIMARY | |

**Reading the table:** PRIMARY = this change directly eliminates the failure. SECONDARY = this change reduces the impact or frequency but does not fully address it.

Of the 11 ranked failures from synthesis document 11, 5 changes provide PRIMARY coverage for 10 of them and SECONDARY coverage for all 11.

---

## Implementation Sequence

These changes are not independent. They must be implemented in order because each feeds the next:

```
Change 4 (Preliminary Spec Package)
    ↓ enables
Change 1 (Intake Form) — now has product data to reference
    ↓ feeds into
Change 3 (Parallel Contractor Brief) — uses intake + spec package
    ↓ runs alongside
Change 2 (All-In Disclosure) — uses intake data for range estimates
    ↓ builds over time into
Change 5 (Contractor Database) — accumulates records from Change 3 outreach
```

**Recommended sequence:**
1. Change 4 first — one-time engineering investment per model, no client-facing process change
2. Change 1 second — must exist before any new client estimates are given
3. Changes 2 and 3 together — both feed from Change 1 intake data
4. Change 5 starts on next project where Changes 1–3 are active

---

*Audit evidence basis: 317 findings across 41 transcripts (Nov 2025–Feb 2026), synthesized in documents 11–15.*
