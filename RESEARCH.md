# Research And Plan Review

Company: BigPanda
Project: `incident-graph-replay`

## Refined Thesis

Agentic ITOps needs replayable proof that incidents are correlated correctly before L1 actions automate response.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product leader would immediately recognize as useful?

## Fresh Sources Checked

- https://www.bigpanda.io/
- https://docs.bigpanda.io/en/bigpanda-aiops.html
- https://docs.bigpanda.io/en/l1-agent.html
- https://arxiv.org/abs/2605.12729

## Plan Excerpt Used

## The Gap

Biggy AI is a black box on two axes that ITOps leaders care about most. **First, attribution.** The Biggy docs explicitly route queries through an LLM but *do not* document which LLM, do not surface per-answer evidence chains, and do not give SREs a way to *verify* that the cited ServiceNow / Jira / Confluence chunks actually justify the recommendation. **Second, regression safety.** Every time BigPanda updates Biggy's prompts, action plans, or underlying LLM (TechCrunch quotes 95% accuracy at beta but does not say which model — [TechCrunch](https://techcrunch.com/2024/04/17/bigpanda-brings-generative-ai-to-itops/)), there is no public way for a customer to *prove* their existing playbook of high-stakes incidents still resolves correctly. For a customer where a Biggy-driven L1 agent failure costs hundreds of thousands per minute, "trust us, beta accuracy was 95%" is a non-starter. Elik's *domain-agnostic AIOps* thesis insists on combining signals across tools — Biggy needs the same epistemic posture inside its own answers.

## The Project — `biggy-verify`

> An open-source evaluation + replay harness for Biggy AI (and any RAG-over-ServiceNow ITOps assistant): record real Biggy traces, build a regression set of "golden incidents," prove with every prompt or model change whether your existing playbooks still resolve.

1. **What it is.** A self-hosted CLI + small web UI (`biggy-verify`) that (a) records Biggy API traces (or any AI Incident Assistant API trace, per [2025 release notes](https://docs.bigpanda.io/en/2025-release-notes)) into a versioned trace store, (b) lets an SRE curate them into a labelled "golden set" of incident-resolution scenarios, (c) re-runs the golden set against any Biggy-compatible endpoint and produces a diff: *resolution-step similarity, action-plan delta, citation overlap, latency, and a hallucination-risk score*, and (d) shows a per-answer **citation grounding** view — for every claim Biggy makes, which ServiceNow ticket or Confluence page actually contains the supporting sentence.
2. **Why it solves the gap.** It turns *"trust us, beta accuracy was 95%"* into *"here are our 312 golden incidents; the latest Biggy update degrades 4 of them with a 73% citation-grounding score on cluster X — investigate before rollout."* It is what *domain-agnostic AIOps* should look like applied *to* AIOps: combining the customer's own ticket history with Biggy's outputs, attributing every claim, and never trusting a black box.
3. **The "wow" moment.** A 90-second demo where we replay 12 golden incidents from a public ServiceNow demo instance through a Biggy-shaped mock; one was injected with a prompt-engineering regression that drops a critical evidence chunk; `biggy-verify` flags it red, highlights the missing citation, and proposes the exact action-plan rule that would have caught it. Live.

## Prototype Plan (the shippable demo)

- **CLI surface:** `biggy-verify record`, `biggy-verify curate`, `biggy-verify replay --against <endpoint>`, `biggy-verify diff <run-a> <run-b>`, `biggy-verify serve` (UI).
- **3 demo inputs:**
  1. *Kafka consumer-lag incident.* A genuinely common ITOps scenario — golden plan ends in "scale consumer group, restart pod, post comment." Demonstrates resolution-skeleton diff under a deliberate prompt regression.
  2. *Database failover misroute.* High-stakes scenario with multi-step plan; demonstrates citation grounding when Biggy correctly cites a 2022 ServiceNow ticket but the cited paragraph is about a different cluster.
  3. *Synthetic LLM-version-bump.* Two endpoints emulating Biggy on two LLMs (we use a mock that swaps responses for `gpt-4o` vs `gpt-4o-mini`-shaped traces); `biggy-verify diff` produces a single-number degradation score and a per-incident table.
- **Expected outputs:** A static HTML report (`biggy-verify report.html`) + a Slack-friendly summary card.
- **Proof metrics:** (a) detect a deliberately injected regression (one missing citation chunk) in <90 s end-to-end; (b) tree-edit-distance score correlates ≥ 0.85 with a held-out 50-incident human-judgment set; (c) full replay of 312 golden incidents under 5 min on a M-class MacBook.


## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
