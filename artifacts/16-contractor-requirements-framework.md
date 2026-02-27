# Contractor Requirements Framework
## What Every Trade Needs to Quote and Execute a Nestron ADU Installation

**Purpose:** This framework defines the complete input set a contractor requires before they can provide a legitimate quote or begin work. It is organized by trade. Each trade section is divided into three tiers:

1. **Product-Level Specs** — Nestron must pre-document these per unit model. They should exist before any client engagement.
2. **Site-Level Data** — Must be collected from the client and site before any contractor is contacted.
3. **Jurisdiction/Code Requirements** — Must be confirmed with the Authority Having Jurisdiction (AHJ) or county before contractor engagement.

Items marked **[BLIND SPOT]** did not appear in the audit transcripts but represent common failure points in ADU installations based on standard construction practice.

---

## Trade 1: Electrical

*Audit anchor: `engineering_specs_missing` — 41 findings, 20 transcripts (49%). Amp service size was not collected until weeks after electrical contractor outreach began.*

### Product-Level Specs (Nestron must pre-document per unit model)

- [ ] Total unit electrical load (amps and watts, at 120V and 240V)
- [ ] Sub-panel size and breaker configuration
- [ ] Electrical panel location on unit (which exterior face)
- [ ] Interior circuit layout: HVAC, kitchen appliances, water heater, lighting
- [ ] HVAC system type and electrical draw (mini-split, resistance heat, etc.)
- [ ] EV charger conduit provision, if included
- [ ] Exterior outlet and lighting locations
- [ ] Outdoor disconnect location and specification

### Site-Level Data (Collect before any contractor call)

- [ ] Distance from main residential panel to ADU placement point (linear feet)
- [ ] Existing main service capacity: total amps, current load, available headroom
- [ ] Service feed type: overhead drop vs. underground lateral
- [ ] Trench path: note any hardscape, mature root zones, or existing underground conduit
- [ ] HVAC system type planned for ADU (confirms electrical load)
- [ ] Whether existing panel can support ADU load or upgrade is needed
- [ ] Generator or solar tie-in planned? Y/N

### Jurisdiction/Code Requirements (Confirm before contractor engagement)

- [ ] Adopted NEC edition (2017, 2020, or 2023)
- [ ] Separate utility meter required for ADU? (Many jurisdictions require this — it changes scope and cost significantly)
- [ ] Permitted sub-panel configuration if separate meter not required
- [ ] Required service size for ADU (100A minimum vs. 200A)
- [ ] Underground conduit material requirement (Schedule 40 PVC, RMC, direct-burial cable)
- [ ] Trench depth requirement
- [ ] Arc-fault and ground-fault protection requirements
- [ ] Permit required for service upgrade? Separate permit vs. combined?
- [ ] Required inspections: rough-in, underground, final

**[BLIND SPOT]** Separate meter requirement is jurisdiction-specific and non-trivial. A separate meter means a separate utility account, a separate meter base, potentially a separate underground lateral from the street, and utility company coordination. This can add $3,000–8,000 and 4–8 weeks for utility work alone. The team had no process for confirming this before estimating electrical scope.

---

## Trade 2: Plumbing / Sewer / Water

*Audit anchor: `sewer_utility_extension` — 37 findings, 18 transcripts (44%). A 250–300 ft utility run was quoted at a flat $4,000 without measuring actual distance or confirming municipal vs. septic.*

### Product-Level Specs (Nestron must pre-document per unit model)

- [ ] Hot and cold supply inlet locations on unit (which face, height off grade)
- [ ] Supply pipe size (3/4" or 1" standard)
- [ ] Drain/waste outlet locations and pipe sizes
- [ ] Vent stack location and required diameter
- [ ] Fixture count: toilets, sinks, showers/tubs (drives fixture unit calculation)
- [ ] Water heater type (tankless electric, tankless gas, tank), location, BTU/kW rating
- [ ] Greywater provisions, if any
- [ ] Cleanout locations

### Site-Level Data (Collect before any contractor call)

- [ ] **Municipal sewer or private septic?** (This is the first branch — all other decisions follow)
- [ ] **If municipal sewer:**
  - [ ] Distance from ADU placement to nearest sewer tap (linear feet)
  - [ ] Confirm whether a lateral tap or main extension is required (lateral = tap into existing branch; main extension = new main line; these are different orders of magnitude)
  - [ ] Sewer tap fee (often set by utility district, $500–5,000+)
  - [ ] Trench path from ADU to tap point
- [ ] **If private septic:**
  - [ ] Septic system age and last inspection/pump date
  - [ ] Rated capacity (gallons per day)
  - [ ] Current number of fixture units served
  - [ ] Reserve capacity for ADU fixture units
  - [ ] Leach field location (affects placement and trench paths)
- [ ] Distance from ADU to water main or meter
- [ ] Water pressure at meter (PSI; confirm adequate pressure at ADU distance)
- [ ] Frost depth (determines burial depth for supply lines)
- [ ] Trench path for both water and sewer runs (confirm no conflicts with electrical, foundation, or landscape)

### Jurisdiction/Code Requirements (Confirm before contractor engagement)

- [ ] Minimum pipe sizes (supply and drain) for ADU per local code
- [ ] Permit required for sewer tap or septic modification? (Separate plumbing permit vs. building permit coverage)
- [ ] Backflow prevention device required at meter? Type?
- [ ] Separate water meter required for ADU?
- [ ] Greywater reuse rules (prohibited in some jurisdictions, incentivized in others)
- [ ] Septic expansion: does adding an ADU require a new perc test and system redesign?
- [ ] Required inspections: underground rough-in (before backfill), final

**[BLIND SPOT — Septic capacity]** If a septic system is operating near capacity, adding an ADU's fixture units can require system expansion or full replacement. Cost: $10,000–30,000. This was not systematically collected for any client. Gabriel's case raised it but was left unresolved in the transcripts.

**[BLIND SPOT — Municipal main extension]** When no sewer lateral exists near the property, the utility district may require the homeowner to pay for extending the public main — not just a private lateral. This is a utility infrastructure cost, not a contractor cost, and can reach $20,000–60,000 for long runs. The $4,000 flat estimate given for Augustine's 250–300 ft run made no distinction between lateral and main extension.

---

## Trade 3: Foundation

*Audit anchor: `engineering_specs_missing` — 41 findings, 20 transcripts (49%). Contractors asked for pier specs (diameter, depth, code requirements); the team could not answer because Nestron engineering had not been completed.*

### Product-Level Specs (Nestron must pre-document per unit model)

- [ ] Unit weight: dry shipping weight and estimated installed/furnished weight
- [ ] Unit footprint: exact exterior dimensions including any overhangs
- [ ] Foundation anchor/bracket type (bolt pattern, anchor diameter, embedment depth)
- [ ] Anchor spacing layout (bearing point locations)
- [ ] Minimum required soil bearing capacity (psf) at each pier
- [ ] Maximum allowable differential settlement
- [ ] Crane attachment point locations (relative to footprint — affects pier layout clearance)
- [ ] If porch/patio attachment is planned: pier layout must extend to patio perimeter — this substantially expands scope

### Site-Level Data (Collect before any contractor call)

- [ ] Soil type (clay, loam, sand, fill, rock) — determines pier type and depth
- [ ] Soil bearing capacity report, if available (geotechnical / soils report)
- [ ] Flood zone designation (FEMA FIRM map — can look up by address)
- [ ] If in flood zone: Base Flood Elevation (BFE) and required freeboard above BFE
- [ ] Frost depth (determines minimum pier depth in cold climates)
- [ ] Site topography and slope (affects pier depth variability and forming cost)
- [ ] Existing underground utilities within foundation footprint (call 811 before any soil work)
- [ ] Setbacks from property lines and existing structures (affects placement)
- [ ] Porch or patio attachment planned? Y/N (if yes, provide dimensions)
- [ ] Any fill soil on lot? (Fill requires deeper piers or helical piers)

### Jurisdiction/Code Requirements (Confirm before contractor engagement)

- [ ] Required foundation type: helical pier, concrete pier, slab, engineered fill (not all types permitted everywhere)
- [ ] Minimum pier diameter and depth per local code
- [ ] Engineering stamp required on foundation plans? (Most jurisdictions: yes)
- [ ] Seismic design category (SDC) — affects anchor connection design
- [ ] Wind uplift zone: basic wind speed and required uplift connection design
- [ ] Hurricane strap / hold-down connector requirements
- [ ] Required inspections: footing inspection before pour, structural frame, final
- [ ] Is a soils report (geotechnical investigation) required before permit issuance?

**[BLIND SPOT — Load specs prerequisite]** Contractors cannot design piers without unit weight and anchor locations from Nestron. These are product-level facts, not site-specific. The team had no document to hand contractors containing these figures. This is the single most direct fix to the "you guys are not ready" contractor feedback.

**[BLIND SPOT — Soils report requirement]** Many jurisdictions require a geotechnical (soils) investigation report as a permit condition for ADUs on pier foundations. This is a third-party cost ($500–2,000) with a 2–4 week lead time and is not a contractor deliverable — it must be ordered separately. The team had no awareness of this requirement.

**[BLIND SPOT — Patio expansion multiplier]** If the client wants a porch or patio attached to the unit, piers must extend to the patio perimeter. This can double or triple the pier count. It was mentioned in transcripts but no contractor brief ever included it as a scope element.

---

## Trade 4: Crane

*Audit anchor: `contractor_readiness_unprepared` — 23 findings, 14 transcripts (34%). Crane cost was informally estimated at $1.5–2K with no contractor verification and no site access assessment.*

### Product-Level Specs (Nestron must pre-document per unit model)

- [ ] Confirmed shipping weight (not an estimate — this is the number crane operators use)
- [ ] Rigging / lift point locations: which faces, height from base, connection type
- [ ] Nestron's built-in craning point specification (this is a competitive differentiator vs. competitors requiring custom rigging)
- [ ] Unit dimensions: length, width, height (for swing clearance and transport permit)
- [ ] Center of gravity location (longitudinal and lateral balance point)
- [ ] Rigging certification requirements, if any

### Site-Level Data (Collect before any contractor call)

- [ ] Crane access path: route from public road to placement site
  - [ ] Minimum path width (for crane carrier)
  - [ ] Ground bearing capacity along path (soft soil, slopes, drainage swales)
  - [ ] Any gates, low-clearance structures, or turns too tight for crane carrier
- [ ] Overhead obstacles along access path and above placement zone:
  - [ ] Utility lines (electrical, communication) — height and lateral distance
  - [ ] Trees — height and canopy spread
  - [ ] Eaves or roof overhangs of existing structures
- [ ] Landing zone dimensions (clear area at placement site during set)
- [ ] Distance from public road to placement point (affects boom requirement and cost)
- [ ] Ground condition at outrigger positions (crane outriggers require stable bearing — soft or sloped ground requires mats)
- [ ] Any utility lines requiring temporary de-energization for swing clearance?

### Jurisdiction/Code Requirements (Confirm before contractor engagement)

- [ ] Permit required for crane on public ROW or street? (Required in most municipalities)
- [ ] Road closure or lane restriction permit required?
- [ ] Utility company notification required for lines within swing radius? Lead time?
- [ ] Flagman or traffic control plan required?
- [ ] Any local restrictions on crane hours (noise, traffic)?

**[BLIND SPOT — Site access multiplier]** The $1.5–2K informal crane estimate reflects a standard site with easy road access and no overhead constraints. Sites with difficult access, soft ground, long distances from road, or overhead utility conflicts require specialty equipment or pre-work (tree trimming, ground matting, utility de-energization). Cost can reach $5,000–15,000+ on constrained sites. No one was collecting access data before estimating crane cost.

**[BLIND SPOT — Utility de-energization lead time]** If overhead power lines are within the crane's swing radius, the utility company must temporarily de-energize them. This is not a same-day service — it requires advance scheduling (often 2–6 weeks) and may involve fees. This was not mentioned in any transcript.

---

## Cross-Trade Blind Spots

The following gaps appeared in no transcript but represent standard practice in ADU installations. These are systemic unknowns — the team has not been asking about them because they don't know to ask.

### 1. Trenching Coordination
Electrical, water supply, and sewer/drain trenches often run parallel paths from the ADU to the house. When all three trades are engaged sequentially (electrical first, as happened with Augustine), each contractor digs a separate trench. When engaged simultaneously with a joint trench plan, a single trench can carry all utilities — reducing cost and landscape disruption by 30–60%. The team was engaging trades sequentially with no coordination layer.

**Fix:** Include trenching path in contractor brief. Send brief to all trades in same week. Ask for joint trench pricing.

### 2. AHJ Pre-Application Meeting
Most counties allow a pre-application or pre-submittal meeting with a plan checker before a permit is formally filed. This is the standard tool used by experienced ADU builders to resolve permitting uncertainty before committing to engineering. The team had no process for requesting these meetings. They would have resolved many of the 72 permitting findings without a paid engineering package.

**Fix:** Add "request pre-application meeting with county building department" as a standard step after intake form completion.

### 3. Utility Locate (811 Call)
In all 50 US states, a utility locate (dial 811) is legally required before any ground disturbance. The locate service marks underground utilities (gas, electric, water, cable) within 2–3 business days at no cost. Locate results affect trench path design and can identify conflicts that change contractor scope. This prerequisite was not mentioned in any transcript.

**Fix:** Add 811 locate as a required step in the pre-contractor engagement checklist. It is free, required by law, and affects scope.

### 4. Soils Report Trigger
Many jurisdictions require a geotechnical (soils) investigation as a condition of foundation permit issuance for ADUs on pier systems. This report ($500–2,000, 2–4 week turnaround) must be ordered from a licensed geotechnical engineer before the permit is submitted. It is not a contractor deliverable. The team had no awareness of this requirement and no process for identifying when it is triggered.

**Fix:** Add "confirm soils report requirement" to jurisdiction research checklist. Budget $1,500 as a contingency line item in all site prep estimates until confirmed not required.

### 5. Energy Code Compliance Report
California requires a Title 24 energy compliance report (and most states have equivalent requirements under IECC). This report is prepared by a licensed energy consultant (not the contractor, not the architect) and must be submitted with the building permit package. Cost: $300–800. Lead time: 1–2 weeks. Missing this requirement delays permit submission. The team had no process for identifying whether this was required in a given jurisdiction.

**Fix:** Add "confirm energy compliance report requirement" to jurisdiction research checklist. Identify a national energy consulting service that can turn reports quickly.

---

*Sources: This framework draws on transcript findings from 41 Nestron sales/coordination calls (Nov 2025–Feb 2026) and standard ADU construction practice. Transcript-derived findings are cited by cluster name. Items marked [BLIND SPOT] represent external domain knowledge not present in transcripts.*
