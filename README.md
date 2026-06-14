# KG-LLM Supply Chain POC

Academic proof-of-concept reproducing the framework from:

> AlMahri, Xu & Brintrup (2024) — *Enhancing Supply Chain Visibility with Knowledge Graphs and LLMs* — arXiv:2408.07705

The main idea is to push further by using exported Bloomberg SPLC (Supply Chain Research) to build the core of the Knowledge Graph. This allows for have a validated core of companies that will be enriched by the LLM scraping. 

**Focal company:** Tesla (EV sector)  
**Goal:** validate the end-to-end pipeline before applying it to the european industrial sector (Sanofi / Merck Healthcare).

---

## What it does

1. **Ingests** ground-truth Bloomberg supplier data
2. **Fetches** Wikipedia articles for key supply chain actors
3. **Extracts** supplier-buyer relationships (NER+RE) via a local LLM (Ollama)
4. **Validates** and stores triplets in DuckDB with a 3-level confidence system
5. **Builds** a unified Knowledge Graph combining LLM extractions and Bloomberg data
6. **Computes** network metrics (betweenness centrality, articulation points, reachability)
7. **Simulates** targeted vs. random supplier removal (Albert, Jeong & Barabási 2000)

---

## Results (current state)

### Supply-chain graph (Company → suppliesTo → Company)

| Metric | Value |
|--------|-------|
| Nodes | 139 |
| Edges | 173 |
| Direct Tesla suppliers (in-degree) | 37 |
| Reachability to Tesla | 28.1% (39 upstream suppliers) |
| Articulation points | 20 (CATL, Nvidia, BYD, Panasonic, LG Energy Solution…) |
| Graph density | 0.0090 |
| Avg clustering coefficient | 0.0158 |

**Top betweenness centrality:** Tesla (0.0019) · Nvidia (0.0017) · BYD (0.0010) · Panasonic (0.0006) · Samsung Electronics (0.0006)

### Full Knowledge Graph (all entity types)

| Metric | Value |
|--------|-------|
| Nodes | 659 |
| Edges | 760 |
| Relationship types | `suppliesTo` 176 · `produces` 285 · `locatedIn` 299 |

### Data sources

| Source | Volume |
|--------|--------|
| Wikipedia articles | 20 (Tesla + 19 key suppliers) |
| LLM extraction (Claude Sonnet 4.6) | 852 nodes · 734 relationships |
| Bloomberg Tier-1 suppliers | 31 confirmed (confidence = 0.95) |

![Supply Chain Graph](graph_supply_chain.png)
![Complete Graph](graph_supply_chain_merged.png)


### Current drawbacks

- The current local setup doesn't allow for a powerful enough LLM to successfully scrape the data from Wikipedia (missed or wrongfully annotated relationships and suppliers). -> the long term solution is to use an API, for now I manually enter the data in claude.ai to scrape the data using sonnet 4.6.
- Bloomberg data is fetched using emlyon Lyon campus' terminals and there is currently no possibility to insert that part in an automated pipeline, export is made through excel or csv files.

## Next steps
- [ ] Claude API integration for automated extraction at scale
- [ ] Expand corpus beyond Wikipedia (annual reports, Bloomberg News, SEC filings)
- [ ] Apply framework to pharmaceutical sector (Sanofi vs. Merck Healthcare)

---

## Architecture

```
kg-llm-poc/
├── src/
│   ├── config.py        # constants, prompts (AlMahri et al.)
│   ├── fetcher.py       # Wikipedia scraper
│   ├── extractor.py     # NER+RE pipeline via Ollama
│   ├── validator.py     # 3-level validation + disambiguation
│   ├── db.py            # DuckDB schema & helpers
│   ├── graph.py         # NetworkX graph construction + metrics
│   └── simulation.py   # targeted vs. random removal simulation
│
├── build_graph.py       # main graph builder (LLM + Bloomberg)
├── ingest_bloomberg.py  # Bloomberg Excel → DuckDB
├── merge_kg.py          # merge Sonnet extraction JSONs → unified KG
├── run_pipeline.py      # full Ollama pipeline
├── run_simulation.py    # robustness simulation
│
├── data/
│   ├── db/              # DuckDB database
│   ├── merged_kg.json   # unified LLM knowledge graph
│   └── raw/
│       ├── *.txt                    # Wikipedia articles
│       ├── bloomberg_tesla_suppliers.xlsx
│       └── sonnet_results/          # per-article LLM extractions
│
└── outputs/             # graphs, metrics, simulation results
```

---

## Stack

| Component | Tool | Notes |
|-----------|------|-------|
| LLM (local) | Ollama · `llama3.1:8b` Q4_K_M | CPU-only, ~3–6 tok/s on ARM64 |
| Database | DuckDB ≥ 1.0 | triplet store |
| Graphs | NetworkX ≥ 3.0 | supply chain metrics |
| Notebooks | JupyterLab ≥ 4.0 | |
| Infra | Oracle A1.Flex · 4 OCPU ARM64 · 24 GB RAM | |
| Python | 3.11+ | |

---

## Setup

```bash
# 1. Install Ollama (auto-detects ARM64)
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.1:8b

# 2. Python environment
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 3. Copy and edit environment variables
cp .env.example .env

# 4. Ingest Bloomberg ground-truth data
python ingest_bloomberg.py

# 5. Run the LLM extraction pipeline
python run_pipeline.py

# 6. Build the unified graph + metrics
python build_graph.py
```

---

## Extraction prompts

The NER+RE prompts follow AlMahri et al. (2024) exactly:

- **3 entity types:** `Company`, `Location`, `Product`
- **3 relation types:** `suppliesTo`, `produces`, `locatedIn`
- **Zero-shot** extraction — no invented relationships
- **JSON output** enforced via Ollama's native format mode

---


## References

- AlMahri, Xu & Brintrup (2024) — arXiv:2408.07705 — *main methodological reference*
- Albert, Jeong & Barabási (2000) — Nature — targeted vs. random removal simulation
- Culot et al. (2023) — JSCM — limits of declarative supply chain databases
# KG-LLMs-docs
