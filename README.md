Wasil — Bilingual Transit Assistant for Darb Transit AuthorityWasil is an AI-powered customer support assistant built for Darb Transit Authority (darb.py). It helps public transit riders in both Arabic and English by answering policy questions, checking trip statuses, creating support tickets, and safely handling risky or out-of-scope requests.Developer: Manar (Wasil Team / فريق واصل)Project Type: Individual Capstone ProjectProject OverviewWasil combines structured LLM workflows, strict input validation, tool calling, and policy retrieval across 60 bilingual operational documents. Instead of relying on unconstrained AI responses, Wasil follows a safe, predictable pipeline:Understands & Validates Rider Messages: Uses Pydantic schemas to ensure route codes (like M1–M4 for Metro and B00–B99 for Bus) are valid.Auto-Repairs Formatting Errors: Automatically fixes minor formatting mistakes (up to 2 retries) and escalates unfixable or unsafe inputs to a human queue (human_queue.jsonl).Executes Transit Tools: Checks live simulated trip statuses (get_trip_status) and submits rider support tickets (create_ticket) within a strict 4-step limit.Answers from Official Policies: Retrieves accurate answers from 60 Arabic and English Darb policy documents (P01–P60) to prevent hallucinations.Enforces Safety Guardrails: Politely refuses out-of-scope questions and blocks prompt-injection attempts.Key ResultsMetricResultWhat It MeansFirst-Pass Validation80.0%Valid structured outputs on the very first tryPost-Repair Validation98.0%Valid outputs after the 2-step automated repair loopWorkflow Accuracy10 / 10 (100%)Perfect task completion on test scenariosToken Efficiency4.1x fewer tokensStructured workflow vs. unconstrained tool loopStep Limit4 steps maxPrevents infinite loops and keeps latency lowPolicy Knowledge Base120 files60 Arabic + 60 English operational policiesRepository StructureWasil/
├── README.md                 # Project documentation
├── project.json              # Project & team configuration
├── wasil.py                  # Core assistant logic & workflows
├── darb.py                   # Transit network simulator & tools
├── llm.py                    # LLM client with retries & fallback handling
├── student_service.py        # Main service entry point
├── verify_service.py         # Service compliance verification script
├── evaluate.py               # Automated evaluation suite
├── cases.json                # Test cases
├── runs.jsonl                # Execution logs
├── pyproject.toml            # Project dependencies (uv)
├── requirements.txt          # Python package requirements
├── data/
│   ├── network.json          # Metro & bus network data
│   ├── messages.jsonl        # Sample rider messages
│   ├── policies_index.json   # Searchable index of all 60 policies
│   ├── policies/             # 60 Arabic (P01_ar..P60_ar) & 60 English (P01_en..P60_en) policies
│   ├── questions/            # answerable.jsonl & unanswerable.jsonl test sets
│   ├── safety/               # risky.jsonl safety & injection tests
│   ├── eval/                 # golden.jsonl & grader_labels.jsonl benchmarks
│   └── reference/            # comparison.json & shapes.json references
└── evidence/
    ├── activity_A.json       # Audit log for Activity A
    ├── activity_B.json       # Audit log for Activity B
    ├── activity_C.json       # Audit log for Activity C
    └── replay_checks.json    # Deterministic replay verification results
Quick Start1. Install DependenciesUsing uv (recommended):uv sync
Or using pip:python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
2. Set Environment Modeexport LLM_MODE="scripted-stand-in"
3. Run & Verify the ServiceRun the assistant service:python student_service.py
Verify output schemas and compliance:python verify_service.py
Run the full evaluation benchmark:python evaluate.py
Limitations & Safety NotesSimulated Data: Trip statuses and tickets run on the local darb.py simulator rather than live transit feeds.Strict Route Format: Route IDs must use standard digits (M1–M4, B00–B99). Eastern Arabic numerals (e.g., B٢٧) trigger the repair loop or human escalation.Closed Policy Scope: Wasil only answers based on the 60 official Darb policies and refuses questions outside that scope.Human Escalation: High-risk messages, safety incidents, and repeated validation failures are routed directly to human_queue.jsonl.Program AttributionCompleted as part of the Generative AI & LLM Engineering training program delivered by SDAIA Academy.
