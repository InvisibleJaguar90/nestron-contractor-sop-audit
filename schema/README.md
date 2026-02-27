# Extraction Schema Reference

This document is the authoritative reference for anyone running Phase 3 (transcript extraction). Read this before extracting from any transcript.

---

## Output Location

Each extracted transcript produces one JSON file in `/extracted/`, named by date:

```
/extracted/2025-11-17.json
/extracted/2026-02-24.json
```

For same-date duplicates, append a letter suffix: `2025-12-09.json`, `2025-12-09b.json`.

---

## Transcript Formats

Before extracting, identify the format by reading the first 100 lines:

| Format | Signal | How to extract |
|---|---|---|
| `raw` | `### 00:00:00` timestamp markers + `**Speaker:** text` | Pull verbatim quotes with timestamps from dialogue |
| `summarized` | `### Summary` header + Gemini bullet points | Extract from bullet descriptions; use bullet label as timestamp ref |
| `hybrid` | Both patterns present | Apply both methods; note source in `timestamp` field |

---

## File-Level Fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `transcript_id` | string | yes | `YYYY-MM-DD` or `YYYY-MM-DDa/b` for duplicates |
| `transcript_date` | string | yes | ISO 8601 date |
| `transcript_filename` | string | yes | Exact original filename |
| `format` | enum | yes | `raw`, `summarized`, or `hybrid` |
| `participants` | array | yes | Canonical names only (see normalization below) |
| `findings` | array | yes | May be empty `[]` if no relevant content |

---

## Finding Fields

Each finding represents one discrete operational observation from the transcript.

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | `T[YYYYMMDD]-F[01..N]` — e.g. `T20260224-F01` |
| `category` | enum | yes | One of 8 values (see below) |
| `subcategory` | string | yes | Emergent label; leave `""` if no clear cluster |
| `description` | string | yes | Grounded summary; min 10 chars; no invented detail |
| `verbatim_quote` | string | yes | Exact quote or `""` — never paraphrase |
| `speaker` | string | yes | Canonical name; `"Multiple"` or `"Unknown"` if needed |
| `timestamp` | string | yes | `HH:MM:SS` for raw; bullet label for summarized; `""` if none |
| `client_context` | string | yes | Client name or `"general"` |
| `confidence` | enum | yes | `confirmed`, `implied`, or `uncertain` |
| `related_categories` | array | yes | Secondary categories; `[]` if none |

---

## The 8 Categories

| Category | What it captures |
|---|---|
| `pain_point` | Something that went wrong or is causing operational friction right now |
| `root_cause` | Why a pain point happened — the underlying cause, not the symptom |
| `knowledge_gap` | Information that was missing and needed at time of action or decision |
| `engineering_dependency` | A technical prerequisite (plans, survey, specs) that was absent or unclear |
| `pricing_issue` | A cost that was surprising, inaccurate, or misaligned with what was communicated to clients |
| `permitting_uncertainty` | Unknown regulatory/county requirements that blocked or could block work |
| `contractor_objection` | Explicit pushback from a contractor — verbal or in response to a request |
| `proposed_fix` | A suggested solution, new process, or SOP-like idea proposed by any participant |

**One finding, multiple categories:** Use `category` for the primary. Put secondary categories in `related_categories`.

Example: A contractor saying "you guys are not ready" is primarily `contractor_objection` but also `knowledge_gap` and `pain_point`. Set `category: "contractor_objection"`, `related_categories: ["knowledge_gap", "pain_point"]`.

---

## Speaker Normalization

Always use canonical names:

| Transcript variation | Canonical name |
|---|---|
| Rob, Robert, Robert France | `Robert France` |
| Choco, Choco Toh | `Choco Toh` |
| Andrew, Andrew Bushnell | `Andrew Bushnell` |
| Multiple speakers / group | `Multiple` |
| Unattributable | `Unknown` |

---

## Confidence Levels

| Level | When to use |
|---|---|
| `confirmed` | Explicitly stated as fact by a participant |
| `implied` | Logically inferred from context; not stated directly |
| `uncertain` | Extractor's best reading; transcript evidence is weak or ambiguous |

Never upgrade `uncertain` to `confirmed` to appear more authoritative. Per project rules: distinguish assumptions from facts.

---

## What NOT to extract

- Social chatter, personal updates, off-topic stories (unless they contain a relevant finding embedded in them)
- Information that is speculative with no evidence (log it as `confidence: "uncertain"` if you do include it)
- Findings that don't fit any of the 8 categories — discard rather than force-fit

---

## Subcategory Guidance

`subcategory` is intentionally not pre-defined. Populate it with natural language drawn from the transcript content. The goal is for Phase 4 to cluster these without pre-imposed assumptions.

Good examples from observed transcripts:
- `"sewer line extension"`
- `"contractor responsiveness"`
- `"pricing estimate gap"`
- `"county permitting unknown"`
- `"site readiness"`
- `"client payment delay"`
- `"engineering spec missing"`
- `"contractor communication protocol"`

---

## Sample Finding (from Feb 24 transcript)

```json
{
  "id": "T20260224-F01",
  "category": "contractor_objection",
  "subcategory": "site readiness",
  "description": "Multiple contractors told Rob that Nestron was not ready to engage them — expecting plans, permitting status, and county approval before quoting.",
  "verbatim_quote": "a couple of them are like, man, like you guys are not ready. Like you guys have no like you guys need everything.",
  "speaker": "Robert France",
  "timestamp": "00:10:06",
  "client_context": "Augustine",
  "confidence": "confirmed",
  "related_categories": ["knowledge_gap", "pain_point"]
}
```

```json
{
  "id": "T20260224-F02",
  "category": "pricing_issue",
  "subcategory": "pricing estimate gap",
  "description": "Rob acknowledged he has been telling clients site prep costs will be $5–10K but incoming quotes suggest this range is significantly understated.",
  "verbatim_quote": "I tell clients it's going to be somewhere like craning utility extension permitting zoning is going to be somewhere between like 5 and 10,000 and I think I'm lying to them because you know the quotes we're getting back it's it's it's it's more expensive",
  "speaker": "Robert France",
  "timestamp": "00:07:26",
  "client_context": "general",
  "confidence": "confirmed",
  "related_categories": ["pain_point", "knowledge_gap"]
}
```

---

## Validation Checklist (before saving each extracted file)

- [ ] All required fields present on every finding
- [ ] No `description` is empty
- [ ] No `category` value outside the 8 defined enums
- [ ] `verbatim_quote` is exact text or `""`  — never a paraphrase
- [ ] `severity` field does NOT appear (reserved for Phase 4 aggregation)
- [ ] `transcript_id` matches filename
- [ ] Speaker names are canonical

---

## Ingestion Strategy Summary

```
for each transcript in /transcripts/:
  1. detect format (raw / summarized / hybrid)
  2. extract date and participants
  3. normalize speaker names
  4. read full transcript
  5. identify findings in all 8 categories
  6. write to /extracted/YYYY-MM-DD.json
  7. run validation checklist
```
