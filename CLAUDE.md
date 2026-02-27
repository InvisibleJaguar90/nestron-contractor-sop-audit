# CLAUDE.md

# Operating Manual for Claude Code

This file defines how Claude Code must operate during implementation.

---

## 1. Per-Task Workflow

For every task:

1. Plan briefly before implementing.
2. Implement the task.
3. Verify correctness and logical consistency.
4. Update any affected documentation if needed.

Do not skip verification.

---

## 2. Discipline Rules

- Do not invent specificity.
- Derive insights only from transcript evidence.
- Do not impose assumed site-prep logic prematurely.
- Keep schema flexible enough to capture unexpected patterns.
- Prefer clarity over cleverness.

---

## 3. Extraction Standards

When extracting from transcripts:

- Capture exact language when relevant.
- Avoid paraphrasing away important nuance.
- Distinguish between:
  - Assumptions
  - Confirmed facts
  - Unanswered questions
  - Contractor feedback
  - Internal uncertainty

---

## 4. Aggregation Standards

When ranking recurrence:

- Prioritize frequency first.
- Consider severity when clearly evident.
- Document rationale for ranking.

---

## 5. Artifact Quality Standards

All generated artifacts must be:

- Structured
- Practical
- Usable by coordinators immediately
- Free of unnecessary abstraction
- Aligned with PRD success criteria

---

## 6. Decision Tree Rules

- Decision nodes must emerge from aggregated transcript data.
- Do not assume technical thresholds unless explicitly derived.
- Branching logic must reflect real recurring uncertainty points.

---

## 7. Completion Standard

Implementation is complete when:

- All artifacts are internally consistent.
- PRD success criteria are satisfied.
- Outputs could realistically reduce coordination chaos.
