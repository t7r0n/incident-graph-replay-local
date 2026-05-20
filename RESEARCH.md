# Research And Plan Review

Project: Incident Graph Replay Local
Project: `incident-graph-replay`

## Refined Thesis

Agentic ITOps needs replayable proof that incidents are correlated correctly before L1 actions automate response.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product leader would immediately recognize as useful?

## Plan Excerpt Used

## The Gap

Agentic incident assistants are black boxes on two axes that ITOps leaders care about most. First, attribution: many assistants surface recommendations without per-answer evidence chains that let SREs verify whether cited ticket, runbook, or wiki chunks actually justify the recommendation. Second, regression safety: when prompts, action plans, retrieval indexes, or underlying models change, customers need a way to prove their high-stakes incident playbooks still resolve correctly. For a customer where an L1 agent failure costs real money per minute, "trust the assistant" is not enough.

## The Project - `incident-graph-replay`

> An open-source evaluation and replay harness for RAG-over-ITOps assistants: record traces, build a regression set of golden incidents, and prove with every prompt or model change whether existing playbooks still resolve.

1. **What it is.** A self-hosted CLI and small web UI that records AI incident-assistant traces into a versioned trace store, lets an SRE curate a labelled golden set of incident-resolution scenarios, re-runs the golden set against any compatible endpoint, and produces a diff: resolution-step similarity, action-plan delta, citation overlap, latency, and hallucination-risk score.
2. **Why it solves the gap.** It turns "trust the assistant" into "here are the golden incidents; the latest update degrades four of them with weak citation grounding on one cluster; investigate before rollout." It combines ticket history with assistant outputs, attributes every claim, and avoids trusting a black box.
3. **The "wow" moment.** A 90-second demo where 12 golden incidents are replayed through an incident-assistant mock; one has an injected prompt regression that drops a critical evidence chunk; the harness flags it red, highlights the missing citation, and proposes the exact action-plan rule that would have caught it.

## Prototype Plan (the shippable demo)

- **CLI surface:** `incident-graph record`, `incident-graph curate`, `incident-graph replay --against <endpoint>`, `incident-graph diff <run-a> <run-b>`, `incident-graph serve` (UI).
- **3 demo inputs:**
  1. *Kafka consumer-lag incident.* A genuinely common ITOps scenario — golden plan ends in "scale consumer group, restart pod, post comment." Demonstrates resolution-skeleton diff under a deliberate prompt regression.
  2. *Database failover misroute.* High-stakes scenario with multi-step plan; demonstrates citation grounding when an assistant cites the wrong paragraph for a different cluster.
  3. *Synthetic LLM-version-bump.* Two endpoints emulate different model behaviors; `incident-graph diff` produces a single-number degradation score and a per-incident table.
- **Expected outputs:** A static HTML report plus a Slack-friendly summary card.
- **Proof metrics:** (a) detect a deliberately injected regression (one missing citation chunk) in <90 s end-to-end; (b) tree-edit-distance score correlates ≥ 0.85 with a held-out 50-incident human-judgment set; (c) full replay of 312 golden incidents under 5 min on a M-class MacBook.


## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
