# Task 15 — Engineering Specification Deficiencies

**Source:** 25 engineering_dependency findings across 22 transcripts, supplemented by engineering-related knowledge_gap and pain_point findings in the engineering_specs_missing cluster (41 findings, 20 transcripts).

**Definition used:** An "engineering specification deficiency" is any instance where a required technical data point — needed either by Nestron's engineering team, by a contractor, or by a permitting authority — was absent at the time it was needed, causing delay, inaccurate estimates, or inability to proceed.

---

## Summary of Required Engineering Inputs

The following technical inputs were confirmed as required at specific points in the process. Each was found to be missing, unknown, or not systematically collected at the time it was needed.

---

### 1. Electrical Service Size (Amperage)
**Required by:** Electrical contractors (for service connection quote), utility companies (for service upgrade assessment)
**Required before:** Any electrical contractor outreach
**Status in corpus:** NOT collected before outreach — confirmed at 200A for Augustine on January 12, weeks after contractor outreach had begun

**Why it matters:** An electrical contractor cannot assess whether existing utility infrastructure supports the unit, whether a service upgrade is needed, or what trenching/conduit work is required without knowing the amp service demand. Without this, no electrical quote is possible.

**What is needed:** Amp service size must be extracted from Nestron's product specifications and included in the pre-contractor technical brief before the first contractor contact. This is a product-level data point, not site-specific — it should be known at the time of unit selection.

---

### 2. Foundation Type and Load Specifications
**Required by:** Foundation contractors (GC or structural), permitting authorities (structural compliance)
**Required before:** Foundation contractor outreach; permitting application
**Status in corpus:** Type was known in some cases (pier/pile for Augustine due to flooding), but load specifications (diameter, depth, bearing capacity) were not engineered until well after contractor engagement began

**Known required inputs for foundation spec:**
- Unit weight and footprint
- Soil bearing capacity (site-specific)
- Flood zone designation and historical flood data
- Planned attachments (patio, platform) — these extend the pier perimeter
- County code requirements for pier diameter and depth

**Confirmed deficiency (verbatim, Feb 12):** Contractors asked for pier specification details (diameter, depth, code requirements) that Robert could not answer because the engineering had not been completed.

**Key complication:** When a patio or platform is built alongside the unit, the pier foundation must be extended to the perimeter of the patio — not just the unit. This increases both scope and cost. This was explicitly noted by Choco and must be captured in the intake process when a client plans any attached structure.

---

### 3. Site Utility Connection Points and Run Distances
**Required by:** All utility contractors (electrical, plumbing/sewer, water), estimators
**Required before:** Any utility cost estimate or contractor quote
**Status in corpus:** Not collected before estimates were given — Augustine's 250–300 foot utility run was unknown when $4,000 was quoted

**Specific inputs required:**
- Location of nearest electrical utility connection point (distance to unit placement)
- Location of nearest water connection point (distance to unit placement)
- Sewer connection method: municipal sewer tap-in location and distance, OR existing septic location and capacity
- Site topography that affects trenching difficulty (slope, rock, existing structures)

**Why it matters:** Utility extension cost is primarily a function of distance and site conditions. Estimating without these inputs produces figures that are structurally guaranteed to be wrong.

---

### 4. Unit Structural Specifications for Custom Orders
**Required by:** Engineering team (for county-specific modification), contractors (for structural compliance)
**Required before:** Any custom configuration quote or county submission
**Status in corpus:** Hurricane-zone specs (180 mph wind resistance, 26-gauge steel) for Brian's Virgin Islands unit were estimated at 10–15% markup without engineering validation

**Jurisdiction-specific engineering requirements confirmed in corpus:**
- **Florida:** Engineer and architect stamped plans addressing hurricane wind resistance and saltwater corrosion — stated as a standard Florida requirement
- **Virgin Islands / hurricane zones:** 180 mph wind resistance and 26-gauge steel spec — raised for Brian
- **Cold climates / energy code zones:** County-specific R-value / insulation specification — no standard Nestron R-value exists; it is county-determined
- **High-wind or seismic zones:** Implied but not specifically documented in corpus

**What is needed:** A jurisdiction-specific engineering requirements matrix — what additional structural specs apply by state/county/zone. This does not need to be comprehensive from day one, but it should be actively built as each new jurisdiction is encountered.

---

### 5. Crane Attachment Points and Site Access Requirements
**Required by:** Crane operators (for rigging plan), site planners
**Required before:** Crane contractor outreach or site placement planning
**Status in corpus:** Craning confirmed as standard requirement for all deliveries. Cost informally estimated at $1,500–$2,000 (Robert, unverified). No evidence of a standard crane brief or product spec card.

**Required inputs for crane quote:**
- Unit weight
- Unit dimensions (for rigging)
- Crane attachment point specifications (Nestron's built-in craning points)
- Site access constraints (road width, overhead obstructions, setback from access point to placement)
- Placement height requirements

**Note:** Choco stated (Jan 8) that Nestron's built-in craning points save thousands of dollars compared to competitors — this is a product differentiator. But without a documented specification, this advantage cannot be communicated to crane operators or used to get accurate quotes.

---

### 6. Permitting-Ready Documentation Package
**Required by:** Permitting authorities, architects/engineers submitting for permit
**Required before:** Permit application; in practice also required by contractors for accurate quoting (chicken-and-egg)
**Status in corpus:** Does not exist before client deposit; plans begin only after deposit payment

**What a permitting package typically requires:**
- Site plan (unit placement, setbacks, utility connections)
- Architectural drawings (floor plan, elevations)
- Structural engineering drawings (stamped where required)
- Foundation design (stamped where required)
- Energy compliance documentation (R-value, insulation, HVAC if applicable)
- Manufacturer's certification or compliance documentation for the unit itself

**The structural problem:** This package cannot be produced without the client's site information. The client's site information is not collected until the project is underway. The project does not formally begin until after deposit. Contractors need elements of this package to quote accurately. This is the chicken-and-egg loop.

**Partial workaround (proposed in transcripts):** Produce a "preliminary specification package" that contains unit-level data (dimensions, weight, amp requirement, foundation load, crane specs) and a draft site plan using client-provided survey data — without full engineering stamps. This would allow contractors to give range estimates before full engineering is complete, breaking the loop partially.

---

### 7. Insulation and Energy Code Compliance
**Required by:** Building authorities (energy code compliance), clients asking about performance specs
**Status in corpus:** Confirmed as county-specific with no Nestron standard. Choco stated explicitly that Nestron builds to each county's specific requirements.

**What is needed:**
- A county lookup process or a standard disclosure statement that explains how insulation spec is determined
- A minimum intake question: what county/climate zone is the site in?
- A process for confirming local R-value requirements before finalizing the unit spec for that client

---

### 8. Septic System Capacity and Condition (Where Applicable)
**Required by:** Plumbing/sewer contractor, permitting authority
**Required before:** Sewer/septic quote
**Status in corpus:** Not systematically collected. Gabriel's septic question was unresolved from the start. No intake process required this information.

**What is needed:**
- Intake question: municipal sewer or private septic?
- If septic: age, capacity, last inspection/pump date, proximity to unit placement
- If septic needs expansion or replacement: this is a major cost event that must be scoped before any estimate is given

---

## Consolidated Engineering Intake Checklist (Derived)

The following inputs must be collected — either from the client, from Nestron's product spec, or from site assessment — before any contractor engagement or client-facing estimate is produced:

**From Nestron product spec (should be known without site visit):**
- [ ] Amp service size (standard and configuration-specific)
- [ ] Unit weight and footprint
- [ ] Crane attachment point specifications
- [ ] Foundation load requirements (standard)
- [ ] Unit dimensions for site planning

**From client intake (required before any estimate):**
- [ ] County and municipality
- [ ] Zoning classification (residential, commercial, agricultural)
- [ ] Land survey or plat showing property boundaries and utility locations
- [ ] Septic vs. municipal sewer confirmation
- [ ] Distance from utility connection to planned unit placement (electrical, water, sewer)
- [ ] Flood zone status and flood history
- [ ] Planned attachments: patio, platform, garage (affects foundation scope)
- [ ] Any existing structures on the property that affect crane access or setbacks

**From site assessment (required before contractor quotes):**
- [ ] Soil condition / bearing capacity (where pier/pile foundation planned)
- [ ] Site access constraints for crane (road width, overhead clearance, distance from access to placement)
- [ ] Topography affecting trenching difficulty

**From county research (required before permitting application):**
- [ ] Minimum habitable square footage
- [ ] Required foundation type for the jurisdiction
- [ ] R-value and energy code requirements
- [ ] Structural requirements (wind zone, seismic zone, hurricane rating)
- [ ] Permit application requirements (stamped drawings, manufacturer certification, etc.)

---

## Structural Observation

Most of these deficiencies have a simple fix: ask the right questions, in the right order, before moving to the next step. The engineering spec deficiencies in the corpus are not the result of technical complexity — they are the result of not having a documented intake sequence that ensures required data is collected before action is taken.

The one exception is the permitting-ready documentation package, which has a structural dependency on client deposit. That constraint is real and requires a process-level solution (preliminary spec package), not just better data collection.

---

*Phase 5 synthesis document. Derived from aggregated Phase 4 data. No new transcript reads were performed.*
*Phase 5 complete. All 5 synthesis documents written. Ready for Phase 6 — Artifact Generation.*
