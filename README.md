# Incident Graph Replay Local

Offline agentic ITOps incident-correlation replay with root-cause and change-risk scoring.

This is a local-first, synthetic-data prototype inspired by a company-specific project plan for **BigPanda**. It is built to demonstrate the engineering shape of `incident-graph-replay` without private data, credentials, external APIs, or hosted services.

## Why it matters

Agentic ITOps needs replayable proof that incidents are correlated correctly before L1 actions automate response.

## What it does

- Generates deterministic synthetic `incident` scenarios.
- Scores each scenario against domain-specific quality gates.
- Produces evidence-backed findings for realistic failure modes.
- Writes a static dashboard, JSON reports, benchmark output, and a portable demo pack.
- Exposes a JSONL tool loop for local agent integration.

## Metrics

- `correlation_precision`
- `root_cause_rank`
- `change_link_rate`
- `automation_safety`

## Failure modes

- `false_correlation`
- `missed_change`
- `unsafe_runbook`
- `sla_risk_blindspot`

## Quickstart

```bash
uv sync --extra dev
uv run incident-graph init-demo --force
uv run incident-graph run-suite
uv run incident-graph verify
uv run incident-graph dashboard
uv run incident-graph benchmark --iterations 100
uv run incident-graph export-demo-pack
```

## Expected outputs

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Validation

```bash
uv run ruff check .
uv run pytest -q
uv run incident-graph run-suite
uv run incident-graph verify
uv run incident-graph benchmark --iterations 100
```

## Demo hook

A bridge-call timeline compresses hundreds of alerts into one causal incident graph with replayable evidence.
