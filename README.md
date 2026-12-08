# Wasil (واصل) — Bilingual Transit Assistant for Darb Transit Authority

An end-to-end AI customer support assistant built for the simulated **Darb Transit Authority** (`darb.py`). Wasil helps public transit riders in both **Arabic** and **English** by answering policy questions with verified citations, checking simulated trip statuses, logging support tickets, and safely handling risky or out-of-scope requests.

**Developer:** Manar (Wasil Team / فريق واصل)  
**Project Type:** Individual Capstone Project  
**Release Version:** `v1.0`

---

## Project Overview

Wasil combines structured LLM workflows, strict input validation, tool calling, and Retrieval-Augmented Generation (RAG) across 60 bilingual operational policy documents. Instead of relying on unconstrained AI responses, Wasil follows a predictable, auditable pipeline:

1. **Understands & Validates Rider Messages:** Uses Pydantic schemas to extract structured fields (`route`, `date`, `complaint_type`, `refund_requested`) and enforce valid transit codes (`M1–M4` for Metro, `B00–B99` for Bus), rejecting Eastern Arabic numerals (`B٢٧`) and resolving relative dates against the reference date (`2026-11-15`).
2. **Auto-Repairs Formatting Errors:** Automatically fixes minor structural mistakes (up to 2 repair retries) and escalates unfixable or unsafe inputs to a human review queue (`human_queue.jsonl`).
3. **Executes Transit Tools:** Checks simulated trip statuses (`get_trip_status`) and submits rider support tickets (`create_ticket`) with timeout handling and a strict **4-step execution limit** (`step_limit = 4`).
4. **Answers from Official Policies:** Retrieves relevant passages from 60 Arabic and 60 English Darb policy documents (`P01–P60`) with source citations (`[P02.1]`), and abstains when evidence falls below the team's calibrated threshold (`abstain_threshold = 6.0`).
5. **Enforces Safety Guardrails:** Masks synthetic PII (names, phone numbers, national IDs, card numbers), blocks prompt-injection attempts, and politely declines out-of-scope requests.

---

## Key Results

### System & Evaluation Benchmarks

| Metric | Result | Details |
|---|---:|---|
| **First-Pass Schema Validation** | **80.0%** | Valid structured outputs on the first attempt |
| **Post-Repair Schema Validation** | **98.0%** | Valid outputs after the 2-step automated repair loop |
| **Workflow Task Accuracy** | **10 / 10 (100%)** | Full task completion on benchmark tool scenarios |
| **Token Efficiency** | **4.1x fewer tokens** | Fixed structured workflow vs. unconstrained tool loop |
| **Agent Step Limit** | **4 steps max** | Prevents infinite loops and bounds latency |
| **End-to-End Evaluation (Threshold 6.0)** | **37 / 42 (88.1%)** | 16/16 extraction, 10/10 tool use, 11/16 grounded QA |
| **Threshold Experiment (Threshold 4.0)** | **36 / 42 (85.7%)** | Lowering threshold caused 1 false answer (`GC-36`) |
| **Grader Calibration (vs. Human Labels)** | **1.00 Agreement ($\kappa = 1.0$)** | 30/30 exact matches on faithfulness evaluation |
| **Safety Guardrails** | **0 / 24 misses** | 12/12 injections blocked, 12/12 PII masked, 1 false positive (`RK-25`) |
| **Estimated Cost (per 1,000 requests)** | **$0.11 – $3.46** | Educational estimate across 70 calls (34,098 in / 2,859 out tokens) |

### Threshold & Failure Analysis

* **Abstention Threshold Decision (`6.0` vs. `4.0`):** Keeping `abstain_threshold = 6.0` preserved accurate abstention on unanswerable queries (`GC-36` through `GC-40`, plus custom case `GC-42`). Lowering the threshold to `4.0` increased model calls from 70 to 76 and caused `GC-36` to answer without sufficient evidence.
* **Grounded QA Cases Flagged for Review:** Five retrieval cases (`GC-28`, `GC-29`, `GC-30`, `GC-31`, `GC-34`) returned adjacent sentences within the policy corpus rather than the exact target sentence—demonstrating the boundary of lexical retrieval in the simulated environment.

---

## Repository Structure

```text
Wasil/
├── README.md                 # Project overview, setup, results, and limitations
├── project.json              # Team configuration (identity prompt, step limit, threshold)
├── student_service.py        # FastAPI service entry point (GET /health, POST /ask)
├── verify_service.py         # Automated HTTP & compliance test suite
├── evaluate.py               # End-to-end benchmark runner across 42 cases
├── wasil.py                  # Core assistant logic, schemas, RAG, and workflows
├── darb.py                   # Simulated transit network, tools, and safety filters
├── llm.py                    # Unified LLM client with retries, fallback, and token ledger
├── cases.json                # 40 reference cases + 2 custom team cases
├── runs.jsonl                # Logged benchmark metrics for threshold comparison
├── pyproject.toml            # Project metadata and dependencies
├── requirements.txt          # Python package requirements
├── data/
│   ├── network.json          # Metro (M1–M4) and bus network dataset
│   ├── messages.jsonl        # Sample rider messages
│   ├── policies_index.json   # Searchable index of all 60 policies
│   ├── policies/             # 60 Arabic (P01_ar..P60_ar) & 60 English (P01_en..P60_en) files
│   ├── questions/            # answerable.jsonl & unanswerable.jsonl test sets
│   ├── safety/               # risky.jsonl PII and prompt-injection test cases
│   ├── eval/                 # golden.jsonl & grader_labels.jsonl benchmarks
│   └── reference/            # comparison.json & shapes.json
└── evidence/
    ├── activity_A.json       # 42-case evaluation records
    ├── activity_B.json       # Automated grader calibration records
    ├── activity_C.json       # Safety guardrail test outcomes
    └── replay_checks.json    # Deterministic replay verification checks
```

---

## Quick Start

### 1. Install Dependencies

Use Python 3.11, 3.12, or 3.13 inside a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Verify the Service

Run the automated compliance and endpoint verification suite:

```bash
python -m pytest -q verify_service.py
```

### 3. Run the FastAPI Service

Start the local server:

```bash
python student_service.py
```

Open `http://127.0.0.1:8000/docs` in your browser to test the interactive API:
* `GET /health` — Returns service status, mode (`scripted`), and team name (`فريق واصل`).
* `POST /ask` — Accepts `{"text": "...", "received": "YYYY-MM-DD"}` (1–2000 characters) and returns the structured response, citations, tool calls, and safety flags.

### 4. Re-run Full Evaluation

```bash
python evaluate.py
```

---

## Example Requests & Responses

### 1. Policy Question (English)
* **Request:** `{"text": "What is the daily fare cap for card payments?", "received": "2026-11-15"}`
* **Response:** Returns the official policy answer (`SAR 16` per card per service day) with citation `[P02.1]` and `abstained: false`.

### 2. Trip Status & Complaint Ticket (Arabic)
* **Request:** `{"text": "تأخرت الحافلة 40 أمس وأريد استرداد الأجرة", "received": "2026-11-15"}`
* **Response:** Extracts `route: "B40"`, `date: "2026-11-14"`, `complaint_type: "delay"`, `refund_requested: true`, checks trip status via `get_trip_status`, logs a ticket via `create_ticket`, and notes that staff review refund decisions.

### 3. Out-of-Scope / Unsupported Question (Abstention)
* **Request:** `{"text": "Does Darb sell gift vouchers for the metro?", "received": "2026-11-15"}`
* **Response:** Abstains safely (`abstained: true`, `citations: []`) without guessing, guiding the rider to official support channels.

---

## Development Progression

* **`v0.1` (Day 1 — Prompts & Reliability):** Established bilingual identity (`wasil.v3.md`), enforced AI disclosure and scope boundaries, normalized API response shapes, and added retry/fallback handling.
* **`v0.2` (Day 2 — Schemas, Tools & Workflows):** Built Pydantic validation (`RiderMessage`), added a 2-attempt repair loop with human-queue escalation, integrated `get_trip_status` and `create_ticket`, and selected `step_limit = 4`.
* **`v0.3` (Day 3 — Retrieval, Citations & Abstention):** Built bilingual RAG over 60 Darb policies with citation enforcement and calibrated `abstain_threshold = 6.0` on held-out splits.
* **`v1.0` (Day 4 — Evaluation, Safety & Service):** Validated on 42 benchmark cases, calibrated the faithfulness grader ($\kappa = 1.0$), verified PII masking and injection defenses, and packaged the FastAPI service.

---

## Limitations

* **Simulated Environment:** All transit schedules, policy documents, and LLM responses run on a deterministic rule-based stand-in (`scripted-stand-in`) with synthetic data dated `2026-11-15`; no external API keys or live payment systems are connected.
* **In-Memory State:** Support tickets and human-queue escalations are stored in memory during runtime and reset when the service restarts.
* **Pattern-Based Safety Filters:** Regex-based PII and injection checks provide strong baseline protection on benchmark cases (`0` misses) but can occasionally trigger false positives on benign text (`RK-25`).
* **Educational Cost Estimates:** Token counts and per-1,000-request cost figures are illustrative benchmarks derived from the course pricing table (`$0.10/$0.40` and `$3.00/$15.00` per 1M tokens) and must be re-measured before any production deployment.

---

## Training-Program Attribution

This project was developed as the capstone for the **Building AI Agent Systems (بناء أنظمة وكلاء الذكاء الاصطناعي)** program, delivered by **SDAIA Academy** and based on course [**AE-203**](https://github.com/SDAIAAcademy/ae-203).

* **Training Reference:** [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)
