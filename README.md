## JT McHorse

Applied AI engineer in Spokane, WA. Design-trained, fourteen years
shipping software — most of it embedded in other people's codebases,
on other people's deadlines.

I build the tooling teams need *after* the demo works.

---

### The portfolio

These repos are one system, not six projects. They share a decision-log
convention (`MEMORY/core_decisions_human.md`, decisions numbered D-00X),
a no-fabricated-benchmarks rule, and a dependency discipline that keeps
every package importable and testable without an API key.

| Repo | What it solves |
|---|---|
| **[llm-eval-harness](https://github.com/jt-mchorse/llm-eval-harness)** | The spine. Every other repo imports it to express evals as code. Versioned golden datasets, LLM-as-judge calibrated against human labels (CI gates on Cohen's κ), regression runner, drift detection, PR-level eval diffs via GitHub Action. |
| **[llm-cost-optimizer](https://github.com/jt-mchorse/llm-cost-optimizer)** | Prompt caching, semantic cache, uncertainty-routed model fallback, batch API. Every savings number traces to a documented rate — nothing fabricated. Embeds into rag-production-kit. |
| **[rag-production-kit](https://github.com/jt-mchorse/rag-production-kit)** | Hybrid retrieval (BM25 + pgvector, reciprocal rank fusion) because dense embeddings miss exact-string queries — account IDs, error codes, product SKUs. Cross-encoder reranking, citation enforcement, cost telemetry. |
| **[chunking-strategies-lab](https://github.com/jt-mchorse/chunking-strategies-lab)** | Five chunking strategies, same corpus, same queries, same embedder — so the strategy is the only variable. The choice that hides in plain sight in every RAG pipeline. |
| **[nextjs-streaming-ai-patterns](https://github.com/jt-mchorse/nextjs-streaming-ai-patterns)** | The UI half. Streaming text, tool-use UI, partial JSON parsing, optimistic updates with rollback, mid-stream recovery. Live demo and real source side-by-side, read from disk so they can't drift. |

---

### How I work

**Decisions are logged, not remembered.** Each repo carries a numbered
decision record explaining why a path was taken and what was rejected.

**Benchmarks are real or absent.** No README quotes a number that
isn't reproducible from a committed script. Where a result depends on
an operator's own data, it says so.

**Limitations are stated.** The calibration set in eval-harness is
self-labeled, and it says so — single-labeler limitations disclosed
in the decision record.

---

Studio work → [os.leftcoaststack.com](https://os.leftcoaststack.com)
LinkedIn → [in/jamesmchorse](https://www.linkedin.com/in/jmchorse/)