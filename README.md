# Incident Graph Replay Local

Agentic ITOps needs replayable proof that incidents are correlated correctly before L1 actions automate response.

The demo hook is concrete: A bridge-call timeline compresses hundreds of alerts into one causal incident graph with replayable evidence.

## Engineering target

Offline agentic ITOps incident-correlation replay with root-cause and change-risk scoring.

## How it works

- Seeds `incident` fixtures for `incident-graph-replay` with both normal operations and faulted paths.
- Computes `correlation_precision`, `root_cause_rank`, `change_link_rate`, and `automation_safety` from deterministic inputs so the result can be reproduced exactly.
- Stress-tests `false_correlation`, `missed_change`, `unsafe_runbook`, and `sla_risk_blindspot` as named failure classes rather than vague edge cases.
- Packages `Incident Graph Replay Local` artifacts for code review, live demo, and regression comparison.

## Run the system

```bash
uv sync --extra dev
uv run incident-graph init-demo --force
uv run incident-graph run-suite
uv run incident-graph verify
uv run incident-graph dashboard
uv run incident-graph benchmark --iterations 100
uv run incident-graph export-demo-pack
```

## Evidence to inspect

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

## Data boundary

Every example in `incident-graph-replay-local` is fabricated for repeatability. Generated outputs are rebuildable artifacts, not source material.
