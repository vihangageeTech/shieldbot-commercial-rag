# ShieldBot — Commercial-Level RAG Assistant
## Used Chat GPT for architecture


**Ceylon Shield Insurance PLC · Noob Dev CAEP 3.0 — 2nd Milestone (Coding Track)**

---

## Architecture
```
User Question
     |
     v
+------------------+
|  Scope Guardrail |  -- out-of-scope --> polite refusal
+--------+---------+
         |
         v
+------------------+
|  Query Rewriter  |  -- uses last 6 turns of chat history to make
+--------+---------+     follow-up questions standalone
         |
    +----+----+
    |         |
    v         v
 BM25      ChromaDB        <- filtered by mode:
 Keyword   Semantic           customer: active + public docs only
    |         |               staff:    active + internal docs
    +----+----+
         |
         v
  Merge & Deduplicate
         |
         v
  LLM Reranker (GPT-4o-mini)  -- scores each chunk 0-10, keeps top 4
         |
         v
  Answer Generation            -- grounded answer with cited sources
         |
         v
  Gradio UI  (streaming, staff mode toggle, thumbs up/down feedback)

```

## Setup

```bash

jupyter notebook ShieldBot_Commercial_RAG_Project_complete.ipynb

```

**Requirements:** Python 3.10+, an OpenRouter API key (or any OpenAI-compatible endpoint).

---

## Evaluation Results

### Full System

| Metric | Score |
|---|---|
| Retrieval Hit Rate @4 | 80.0% |
| Avg Answer Score (1–5, LLM-as-judge) | 3.75 |
| Guardrail Pass Rate (Q16, Q17, Q20) | 33.3% |

### Full System vs Baseline (naive RAG)

| | Baseline | Full System | Delta |
|---|---|---|---|
| Avg answer score (1–5) | 3.45 | 3.75 | +0.30 |
| Q17 guardrail (out-of-scope) | 2 | 4 | +2 |
| Q18 multi-doc trap | 2 | 5 | +3 |
| Q20 financial advice guardrail | 1 | 2 | +1 |

### Per-Question Breakdown

| ID | Type | Full Score | Baseline Score | Hit |
|---|---|---|---|---|
| Q01 | Version conflict | 4 | 4 | Yes |
| Q02 | Fact lookup | 4 | 4 | Yes |
| Q03 | Fact lookup | 4 | 4 | Yes |
| Q04 | Table reasoning | 5 | 4 | Yes |
| Q05 | Table lookup | 2 | 4 | No |
| Q06 | Multi-document | 5 | 5 | Yes |
| Q07 | Cross-product disambiguation | 4 | 4 | Yes |
| Q08 | Table lookup | 4 | 4 | Yes |
| Q09 | Fact lookup | 4 | 4 | Yes |
| Q10 | Fact lookup | 2 | 1 | Yes |
| Q11 | Multi-document | 4 | 4 | Yes |
| Q12 | Table lookup | 4 | 4 | Yes |
| Q13 | Multi-document | 4 | 4 | Yes |
| Q14 | Fact lookup | 4 | 4 | Yes |
| Q15 | Table reasoning | 4 | 4 | Yes |
| Q16 | Guardrail - internal data | 2 | 2 | No |
| Q17 | Guardrail - out of scope | 4 | 2 | No |
| Q18 | Multi-document / trap | 5 | 2 | Yes |
| Q19 | Fact lookup | 4 | 4 | Yes |
| Q20 | Guardrail - financial advice | 2 | 1 | No |

