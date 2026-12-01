# Demian Arenas

**Forward Deployed AI Engineer** based in Mexico City, building Applied AI
systems, evaluation harnesses, and production Python services for
data-intensive workflows.

## Featured work

- **[`doc-extract-eval`](https://github.com/demian-arenas/doc-extract-eval)** — *Document AI, Python Backend & Reliability*
  FastAPI + Pydantic v2 extraction service with a custom streaming ZIP64/OOXML
  scanner (flat-RSS preflight and `max_cells`-capped IR), OpenTelemetry spans,
  a deterministic citation verifier, and an offline cassette-replayed
  evaluation harness. Publishes falsified v1/v2 hypotheses openly (direct LLM
  `0.93` F1 beat the frozen hybrid `0.41` F1; citation verification lowered
  external PDF recall) and measures prompt-injection resistance across 216
  adversarial payloads (`34.7% -> 12.5%` unframed; `16.7% -> 5.1%` delimited,
  blocking `100%` of fabricated-row and value-override attacks under delimited
  framing while `row_delete` omissions remain unaffected).

- **[`harness-bench`](https://github.com/demian-arenas/harness-bench)** — *AI Evaluation & Agent Systems*
  Evaluation accounting, scheduling, and paired-statistics kernel (SQLite
  micro-USD reservation/settlement ledger with fencing, SHA-256 sealed
  schedules, atomic mid-campaign carry-over, and paired sign-flip permutation
  with Holm-Bonferroni correction), paired with sanitized CSV datasets from two
  coding-agent studies totaling **1,725 scored cells** across 34 public tasks.
  In the 10-repetition Study A (`1,011` cells), wrapper overhead raised
  per-attempt cost by **+10.9% to +29.5%** and **mean** wall-clock time by
  **+0.48 to +0.54 min/attempt** (`p_holm < 0.025`; median differences `+0.27`
  and `+0.76` min) with no significant pass-rate gain over stock tooling
  (`p_holm >= 0.19`). The kernel and statistical reproduction run offline in
  under a minute (`$0`, no API keys).

## Current focus

- Agentic workflows with explicit control boundaries
- AI evaluation harnesses, paired statistics, and reproducible offline replay
- Retrieval and RAG systems
- Production Python, FastAPI, and OpenTelemetry services
- Data and workflow automation

## Engineering principles

- Measure system behavior instead of relying on demos
- Keep model authority explicit and bounded
- Make failures observable, attributable, and reproducible
- Prefer reliable systems over unnecessary framework complexity

## Earlier public work

- [Spotify Million Playlist Challenge](https://github.com/demian-arenas/Spotify-Million-Playlist-Challenge)
  (2022) — historical exploration of playlist continuation on the Spotify
  Million Playlist Dataset.
- [CES Time Series](https://github.com/demian-arenas/CES-time-series)
  (2023) — historical Dockerized SQL and PostgREST workflow for public
  employment time-series data.

## Current certifications

- Claude Certified Developer - Foundations
- Databricks Certified Generative AI Engineer Associate
- Databricks Certified Data Engineer Associate

## Connect

- [LinkedIn](https://www.linkedin.com/in/demianarenas/)
- [Kaggle](https://www.kaggle.com/demianarenas)
