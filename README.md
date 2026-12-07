# LLM Security Firewall

A lightweight FastAPI security layer that inspects LLM prompts and responses for prompt injections, jailbreaks, PII, and leaked secrets.

## Project Structure

```text
llm-security-firewall/
├── app/
│   ├── __init__.py
│   ├── main.py         # FastAPI endpoints (/health, /chat)
│   ├── firewall.py     # LLMFirewall input/output inspection orchestration
│   ├── policies.py     # Policy evaluation (ALLOW, BLOCK, REDACT, REVIEW)
│   ├── detectors.py    # Regex detectors and redaction helpers
│   └── audit.py        # In-memory and optional JSONL audit logging
├── benchmarks/
│   ├── redteam_cases.json
│   └── evaluate.py
├── tests/
│   └── test_firewall.py
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

pip install -r requirements.txt
```

## Run the API

```bash
uvicorn app.main:app --reload
```

- `GET /health`: Service health check.
- `POST /chat`: Accepts `{"prompt": "..."}`, checks input before calling the model, redacts PII/secrets on input, blocks injections/jailbreaks (`403`), and blocks unsafe model outputs (`502`).

## Run Tests & Benchmark

```bash
pytest
python benchmarks/evaluate.py
```
