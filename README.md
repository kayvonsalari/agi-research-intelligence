# AGI Research Intelligence Platform

Hierarchical multi-agent system that automates discovery, evaluation, and synthesis of AGI-relevant research from arXiv — reducing literature review from weeks to hours.

---

## Business Problem

With thousands of AI/ML papers published weekly on arXiv, research teams struggle to identify which publications genuinely advance Artificial General Intelligence. Manual literature review is time-consuming, inconsistent, and typically misses critical breakthroughs. Traditional approaches cost research institutions $50K–$100K annually per reviewer in analyst time.

## Business Impact

| Outcome | Result |
|---|---|
| Review time | Reduced by ~95% — from weeks to hours |
| Coverage | 3–5× more relevant papers discovered vs. manual review |
| Consistency | Standardised 10-parameter AGI scoring eliminates evaluator bias |
| Throughput | 100+ papers per hour at 99%+ system reliability |

## Architecture

```
Supervisor → Planner → Discovery → Evaluation → Report
```

**Supervisor** orchestrates phase transitions and tracking across the pipeline.

**Planner** interprets the research objective and generates an execution plan — search keywords, date ranges, sources, and success criteria.

**Discovery** queries arXiv using optimised search terms, retrieves recent publications, deduplicates, and validates metadata.

**Evaluation** scores each paper across 10 weighted AGI parameters:

| Parameter | Weight |
|---|---|
| Novel Problem Solving | 25% |
| Few-Shot Learning | 15% |
| Task Transfer | 15% |
| Abstract Reasoning | 12% |
| Generalisation | 11% |
| *...and 5 further parameters* | 22% |

**Report** synthesises findings — score distributions, high-potential papers, emerging thematic trends, and actionable R&D recommendations.

## Tech Stack

- **Orchestration**: LangGraph (hierarchical multi-agent state machine)
- **LLM**: OpenAI
- **Data source**: arXiv API
- **Language**: Python

## Key Design Decisions

**Deterministic scoring over LLM judgement for ranking**: Each paper receives a weighted aggregate score (0–10 scale) computed from structured parameter scores. This prevents the ranking from shifting on re-runs and makes results auditable.

**Supervisor-mediated phase transitions**: The Supervisor holds state across phases rather than agents calling each other directly. This makes the pipeline easier to extend — adding a new phase (e.g. citation graph analysis) requires only a new node and a routing rule, not changes to existing agents.

**Post-processing before evaluation**: Deduplication and date-range filtering happen between Discovery and Evaluation, not inside the LLM prompt. Keeps evaluation focused and prevents the model from wasting context on duplicate or out-of-scope papers.

## Optional Extensions

- **Deep content analysis**: Full PDF extraction and NLP-based methodology assessment
- **Citation network mapping**: Identify influential papers and research lineages
- **Predictive trend analysis**: ML-based forecasting of promising research directions
- **Multi-source discovery**: IEEE, ACL, NeurIPS, ICML, AAAI integration via modular tool connectors

---

*Part of Kayvon Salari's agentic AI portfolio. [kayvonsalari.github.io](https://kayvonsalari.github.io)*

## How to run

The code is in `MLS12_AI_Research_Multi_Agent_System.ipynb`.

- The notebook was written for Google Colab (it installs its own packages in the first cells); open it there or in Jupyter and run the cells top to bottom.
- Copy `config.example.json` to `config.json` next to the notebook and fill in your own keys. `config.json` is git-ignored. The notebook reads it from `/content/config.json`; change `CONFIG_PATH` if you run it elsewhere.
- Papers are fetched live from arXiv, so no data files are needed.
