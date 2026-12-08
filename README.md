# VAYU

> Evidence-first AI debugging for data pipelines.

VAYU helps data engineers investigate failed pipelines with structured, reviewable diagnoses rather than generic chatbot answers.

**Live product:** https://vayufix.com

## What VAYU is built for

- Airflow failures
- Spark and PySpark failures
- Kafka issues
- SQL pipeline errors
- Python data-pipeline failures

## How it works

1. A user provides pipeline code, logs, stack, and version.
2. VAYU identifies likely root causes and extracts supporting evidence.
3. It returns a structured investigation with:
   - Root cause
   - Confidence level
   - Evidence from the supplied logs and code
   - Assumptions and review boundaries
   - Suggested fix and prevention guidance
  
## Product preview

### Investigation workspace

Users select their data stack, provide the relevant failure context, and begin an investigation from one workspace.

![VAYU investigation workspace](assets/debug-workspace.png)

### Incident review and safety boundaries

VAYU records incident signals, presents the available evidence, and makes uncertainty explicit. In this synthetic example, the system correctly marks the report as inconclusive because no real failure evidence exists.

![VAYU incident safety workflow](assets/incident-safety-workflow-clean.png)

## Engineering principles

- **Evidence before assertion** — diagnoses should point to the supplied failure evidence.
- **Explicit uncertainty** — low-confidence conclusions must be visible to the user.
- **Safe handling of sensitive input** — secrets and sensitive content are detected and handled before model processing.
- **Idempotent investigations** — repeated submissions should not create duplicate work.
- **Human review remains required** — VAYU assists engineers; it does not autonomously deploy fixes.

## Technology

- React and TypeScript
- FastAPI and Python
- PostgreSQL
- Redis / Valkey
- Docker
- Cloud deployment and managed data services

## Public repository scope

The VAYU application source code is private.

This repository exists to document the product’s engineering approach, safety principles, supported workflows, and selected public artifacts.
