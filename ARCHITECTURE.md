# ARCHITECTURE.md

# Architectural Framing

This document defines boundaries and decision areas. It is not a final technical blueprint.

---

## 1. System Type

This is a one-time Operational Intelligence System composed of:

1. Transcript ingestion layer
2. Structured extraction engine
3. Aggregation and pattern detection layer
4. Synthesis and artifact generation layer

---

## 2. Known Inputs

- 50–100 Gemini meeting transcripts
- Speaker-labeled
- Lightweight markdown or text files

---

## 3. High-Level Flow

Phase 1: Transcript Parsing
- Process transcripts individually
- Extract structured elements

Phase 2: Structured Data Store
- Normalize extracted findings into consistent schema

Phase 3: Aggregation Engine
- Count recurrence frequency
- Detect theme clusters
- Rank systemic issues

Phase 4: Artifact Generator
- Generate SOP v2
- Generate checklists
- Generate escalation logic
- Generate engineering question list
- Generate decision tree based on discovered nodes

---

## 4. Major Decision Areas

### A. Extraction Method
To be determined by Claude Code.

### B. Data Schema Design
Must include structured tags but schema specifics are delegated.

### C. Recurrence Ranking Method
Claude Code may use frequency, severity heuristics, or clustering.

### D. Output Formatting
Final artifacts must be structured and practical, not narrative-only.

---

## 5. Decisions Explicitly Deferred

- Exact parsing strategy
- Storage format (in-memory vs intermediate files)
- Clustering method
- Ranking heuristics
- Implementation tooling

Claude Code may choose appropriate methods within constraints.

---

## 6. Boundaries

The system must:
- Avoid invented specificity
- Avoid pre-imposed technical assumptions
- Derive decision-tree logic from data
- Avoid over-engineering beyond audit scope

---

## 7. Tradeoffs

Accuracy vs Speed:
Structured extraction prioritized over speculative insight.

Depth vs Over-Optimization:
System must surface real systemic patterns, not hypothetical strategy layers.

Completeness vs Practicality:
Outputs must be actionable by coordinators immediately.
