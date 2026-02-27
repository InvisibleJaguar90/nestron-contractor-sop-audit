# PRD.md

# Project: Site Prep Operational Intelligence & SOP Redesign Tool

## 1. Purpose

Build a one-time Transcript Intelligence Tool that analyzes internal Gemini meeting transcripts to identify systemic failures, recurring coordination pain points, missing specifications, and structural weaknesses in Nestron’s site preparation coordination process.

The tool will produce structured outputs that directly enable a redesigned Site Prep SOP (v2) and operational playbook.

This is not a transcript summarizer. It is an operational systems redesign tool.

---

## 2. Why This Exists

Site prep coordination (utilities, trenching, sewer, electric, piers, craning, permitting) has become a recurring operational pain point.

Observed issues include:
- Going into contractor calls unprepared
- Lack of standardized contractor briefing materials
- Inconsistent or inaccurate pricing expectations
- Missing engineering specifications at time of outreach
- Permitting uncertainty
- Contractor feedback that “you guys are not ready”
- Repeated chaos and reactive handling

The business risk includes:
- Margin erosion
- Client distrust
- Contractor disengagement
- Internal stress and inefficiency

This tool exists to extract systemic insight from past discussions and redesign the process deliberately.

---

## 3. Who It Is For

Primary Users:
- Andrew
- Rob
- Choco
- Future project coordinators

Secondary Stakeholders:
- Engineering (for specification clarity)
- Management (for structural decisions and risk awareness)

---

## 4. Core Functional Behavior

The system must:

1. Ingest 50–100 labeled meeting transcripts.
2. Extract structured data from each transcript:
   - Pain points
   - Root causes
   - Proposed fixes
   - Knowledge gaps
   - Engineering dependencies
   - Contractor objections
   - Pricing discrepancies
   - Permitting uncertainties
3. Aggregate extracted data across transcripts.
4. Detect recurring themes.
5. Rank frequency and systemic severity.
6. Generate synthesis artifacts:
   - Site Prep SOP v2
   - Contractor Coordination Playbook
   - Pre-Call Checklist
   - Engineering Spec Requirements List
   - Escalation Matrix
   - Pricing Benchmark Framework
   - Decision Tree (derived from analysis, not pre-defined)
   - Management Briefing (optional strategic recommendation)

---

## 5. Explicit Non-Goals

- This is not a CRM system.
- This is not a live operational coordination tool.
- This is not a real-time meeting assistant.
- This is not a replacement for engineering or permitting professionals.
- This is not constrained to specific technical site prep assumptions.

---

## 6. Success Criteria

The project is successful if:

1. Coordinators never enter contractor calls unprepared again.
2. Engineering receives a clean, prioritized list of required specs.
3. Recurring coordination chaos is reduced significantly.
4. Pricing assumptions are grounded in structured evidence.
5. The redesigned SOP is structured, explicit, and usable.
6. A new coordinator could follow the playbook without improvising fundamentals.

---

## 7. Constraints

- One-time audit of existing transcripts.
- Speaker-labeled transcripts are available.
- No sensitivity or privacy restrictions.
- Architecture decisions may be delegated to Claude Code where unspecified.
- Decision-tree structure must emerge from analysis, not be pre-imposed.

---

## 8. Open Strategic Permission

The tool may conclude that:
- Internal coordination should be restructured
- Responsibilities should shift
- External specialists should be considered

However, outputs must still strengthen the current team’s performance immediately.
