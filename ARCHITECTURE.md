# Paper–Code Consistency Checker (v0)

## Goal

Build a **tiny, deterministic tool** that checks whether a research paper’s *descriptive claims* align with what is **present in the associated codebase**.

This tool does **not** judge correctness.
It only flags **descriptive mismatches**.

---

## Non-Goals (Explicit)

* ❌ No semantic equivalence checking
* ❌ No correctness verification
* ❌ No performance or benchmark validation
* ❌ No automatic “paper is wrong” conclusions

This is **linting**, not peer review.

---

## Scope (v0)

**Single check only:**

> Claim → Code Entity Consistency

---

## Inputs

1. **Paper**

   * Format: PDF or Markdown
   * Provided as a file path

2. **Codebase**

   * Local directory path
   * Python code only (v0 constraint)

---

## Outputs

A **single JSON report**, machine-readable only.

```json
{
  "claims_without_code": [],
  "code_without_claims": [],
  "ambiguous_matches": [],
  "metadata": {
    "paper_path": "",
    "codebase_path": ""
  }
}
```

No prose. No explanations. No scoring.

---

## High-Level Architecture

```
paper_code_checker/
├── main.py
├── extract_claims.py
├── extract_code_entities.py
├── match_entities.py
├── schema.py
└── README.md
```

---

## Module Responsibilities

### `main.py`

* Orchestrates the pipeline
* Handles CLI args
* Writes final JSON report

---

### `extract_claims.py`

**Purpose:**
Extract structured *claims* from the paper.

**Process:**

1. Load paper text (PDF → text or Markdown)
2. Identify sentences that look like **implementation claims**
3. Extract **named entities** from each claim

**LLM Usage (allowed here):**

* Sentence classification: “Is this an implementation claim?”
* Entity extraction

**Output schema:**

```json
[
  {
    "claim_text": "",
    "entities": ["Transformer", "KL divergence", "autoencoder"]
  }
]
```

---

### `extract_code_entities.py`

**Purpose:**
Extract *what actually exists* in the codebase.

**Process:**

* Walk Python files
* Parse AST
* Extract:

  * Class names
  * Function names
  * Filenames
  * Key symbols in training loops

**NO LLM CALLS HERE.**
This must be deterministic.

**Output schema:**

```json
{
  "classes": [],
  "functions": [],
  "files": []
}
```

---

### `match_entities.py`

**Purpose:**
Compare paper claims to code entities.

**Matching rules:**

* Case-insensitive string match
* Substring match allowed
* No semantic guessing

**Classification logic:**

* Entity in claim but nowhere in code → `claims_without_code`
* Entity in code but never mentioned → `code_without_claims`
* Partial or fuzzy match → `ambiguous_matches`

---

### `schema.py`

Defines shared data structures and validates JSON output.

---

## Control Flow

1. Load paper
2. Extract claims + entities (LLM)
3. Extract code entities (AST)
4. Match claims ↔ code
5. Emit JSON

At **any ambiguity**, classify as ambiguous. Never guess.

---

## LLM Usage Policy (Hard Rules)

* LLMs may:

  * Classify sentences
  * Extract entities into structured JSON

* LLMs may NOT:

  * Decide correctness
  * Invent code entities
  * Resolve ambiguity

LLMs produce **candidates**, not authority.

---

## CLI Interfacehttps://github.com/Amitav-Krishna/claimlint

```bash
python main.py \
  --paper path/to/paper.pdf \
  --code path/to/codebase/ \
  --out report.json
```

---

## Completion Criteria (Definition of Done)

* Tool runs end-to-end on at least **one real paper + repo**
* JSON output conforms to schema
* At least one mismatch is detected on real input
* No crashes on missing or unclear data

If all four are true, **ship it**.

---

## Constraints (Do Not Violate)

* ≤ 500 LOC total
* Python stdlib + one PDF parser
* One LLM model only
* One responsibility per file
* No retries, no agents inside agents

---

## Future Extensions (Explicitly Deferred)

* Architecture diagram comparison
* Loss equation parsing
* Dataset consistency
* Citation checking

None of these belong in v0.

---

## Guiding Principle

> If the tool ever says “this paper is wrong”, it is a bug.

The only valid outputs are:

* “not found”
* “found”
* “uncertain”
