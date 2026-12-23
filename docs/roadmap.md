# Project Roadmap

## Part 1 — Model Development

Objective: determine whether personalized handwriting recognition improves on pretrained models for Goodnotes notes.

Deliverables: versioned dataset, baseline benchmark, fine-tuning experiments where justified, error analysis, model card, reproducible inference demo.

See [model development timeline](model_development_timeline.md) for tasks and the Week 3 go/no-go gate. Estimated 5–7 weeks part-time, subject to feasibility.

## Part 2 — ML Systems Engineering

Objective: make ingestion and inference reliable and reproducible.

Deliverables: versioned artifacts, incremental PDF ingestion, model registry, inference interface, tests, monitoring of latency and failures, source-linked Markdown output.

Exit criterion: a new PDF can be processed reproducibly without overwriting reviewed notes.

## Part 3 — Retrieval and Ranking

Objective: retrieve relevant evidence from the knowledge base.

Deliverables: query/relevance benchmark, lexical and dense retrieval baselines, hybrid retrieval and reranking comparisons, Recall@K/MRR/nDCG and latency measurements, source-grounded Q&A.

Exit criterion: a documented retrieval configuration selected using evaluation evidence.

## Part 4 — Personalized Learning

Objective: recommend useful review material based on learning history.

Deliverables: concept and review tracking, heuristic recommendation baseline, feedback collection, evaluation of retention and recommendation usefulness. Explore learned ranking only if sufficient interaction data exists.

Exit criterion: a usable review workflow with measured outcomes and documented limitations.

## Scope constraints

Prioritize transferable ML skills and practical utility. Avoid paid infrastructure until justified. Later phases are directional, not committed schedules.
