<div align="center">

# EchoOrigin AI

**Information Independence Intelligence**

*Trace the origin. Measure the independence. Understand the evidence.*

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![SQLite](https://img.shields.io/badge/SQLite-FTS5-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/fts5.html)
[![ONNX](https://img.shields.io/badge/ONNX-Runtime-005CED?logo=onnx&logoColor=white)](https://onnxruntime.ai/)
[![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JS-215B4C)](#interactive-studio)

**Created by Sachet Sandeep Utekar**

**[Launch EchoOrigin AI →](https://echoorigin-ai.onrender.com)**

[What it does](#why-echoorigin) · [Architecture](#system-architecture) · [Demo](#try-an-investigation) · [Run locally](#getting-started) · [Evaluation](#testing-and-evaluation)

</div>

> **Public project showcase.** This repository contains the original project documentation, technical report, data and visual evidence. The application source, tests and deployment configuration are maintained separately in a private repository. Historical implementation and development descriptions below provide technical context; they are not runnable from this public repository.

[**Live application**](https://echoorigin-ai.onrender.com/) · [**Technical documentation**](Technical-Documentation.pdf) · [**Public datasets**](DATASETS.md) · [**Dashboard preview**](Dashboard.png)



---

## Why EchoOrigin?

When dozens of publications repeat the same claim, the number of articles can create an illusion of independent corroboration. EchoOrigin AI investigates the information behind search results rather than treating publication volume as evidence strength.

A single original release can be cited by a wire service and syndicated by many outlets. EchoOrigin distinguishes **documented attribution** from **inferred wording similarity** and exposes the relationships for human inspection.

It is an information provenance and evidence research platform, not a truth oracle, universal web crawler, or automated fake-news classifier.

```mermaid
flowchart LR
  A[Original report] --> B[Wire service]
  B --> C[Publisher A]
  B --> D[Publisher B]
  B --> E[Publisher C]
  F[Separate original report] --> G[Publisher D]
```

In this illustrative example, six reporting documents do not establish six independent evidence sources.

## Interactive Studio

The V3 web studio is designed around a search-first editorial experience. Uploading files is optional.

| Capability | Description |
| --- | --- |
| Federated search | Search public news, research, official documents and general reference indexes. |
| Primary-source discovery | Run a separate query expansion for original reports and official statements. |
| Evidence DNA | Interactive constellation of source families, documented links and inferred wording relationships. |
| Evidence inspector | Inspect source metadata, excerpts, link rationale and direct publication links. |
| Timeline replay | Explore how dated results appear over time; distinguish dates of publication and indexing. |
| Evidence register | Filter and sort retrieved records, then inspect individual findings. |
| Evidence brief | Extractive overview of candidate groups with source links; not a model-generated factual verdict. |
| Optional JSON import | Compare a custom set of documents and supplied source references. |
| Investigation export | Save the active records, relationships, provider statuses and candidate roots as JSON. |

## System architecture

```mermaid
flowchart TD
    Q[Search query and date cutoff] --> S[Federated retrieval]
    S --> N[News indexes]
    S --> G[Government and research indexes]
    S --> A[Saved evidence archive]
    N --> P[Normalize date, URL and metadata]
    G --> P
    A --> P
    P --> R[Deduplicate and rank candidates]
    R --> E[Provenance and similarity engine]
    E --> D[Documented references]
    E --> W[TF-IDF wording similarities]
    D --> C[Candidate source families]
    W --> C
    C --> V[Interactive constellation and evidence inspector]
    C --> X[Evidence brief and JSON export]
    A --> L[Optional local neural research]
    L --> M[MiniLM retrieval]
    M --> I[DeBERTa NLI]
    I --> T[Qwen2.5 generation]
```

### Two execution modes

| | Public web studio (V3) | Local neural research (V2, retained) |
| --- | --- | --- |
| Entry point | `studio_server.py` | `main.py` |
| Retrieval | Federated indexes, archived records, lexical ranking | BM25, MiniLM semantic retrieval, RSS |
| Provenance | Explicit attribution, shared source assets, TF-IDF connected components | Reference graph, TF-IDF, latent semantic analysis |
| Generative AI | Not enabled in this lightweight deployment | Qwen2.5-0.5B Instruct with ONNX Runtime |
| Verification | Traceable evidence inspection | DeBERTa NLI with numerical and temporal safeguards |
| Dependencies | Python standard library and SQLite FTS5 | ONNX Runtime, tokenizers, NumPy, certifi |
| Infrastructure | Free Render web service; live deployment verified | Local CPU, model download at first setup |

The local mode is preserved rather than silently substituting an extractive result for an LLM-generated answer.

## Data and search providers

### Archived corpus

The original bundled archive contains **25,622 records**, collected through December 27, 2026. A separately reviewed December 30 sample adds seven news/source records. The default live search date cutoff is December 30, 2026.

| Collection | Records | Coverage |
| --- | ---: | --- |
| Federal Register | 25,543 | Unique records from January through December 27 queries; includes title-only records |
| GovInfo | 47 | Selected December document matches |
| National Weather Service | 21 | Historical weather story captures |
| US employment reporting | 11 | November payroll reporting, published in December |
| December 30 reviewed sample | 7 | Meta regulator and Ford wire-reporting cases |

### On-demand search

| Provider | Role |
| --- | --- |
| [Google News RSS](https://news.google.com/) | News headline discovery |
| [GDELT DOC API](https://www.gdeltproject.org/) | News metadata and index-date discovery |
| [Bing](https://www.bing.com/) | General web results and a separate primary-source query expansion |
| [Federal Register API](https://www.federalregister.gov/developers/documentation/api/v1) | Government records and official documents |
| [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) | DOI and research publication metadata |
| [Wikipedia](https://en.wikipedia.org/) | Contextual references, not primary-source verification |

The search studio shows provider availability and counts. A provider may return rate limits, stale results, imprecise dates, or no records. Search results are bounded and are not comprehensive across the open web. Google News links may redirect to a publisher.

No paid API key is required for the implemented public studio. Source material retains its original rights. The project uses metadata, short excerpts and links rather than redistributing full publisher articles.

## Try an investigation

### 1. Meta's Italian privacy fine — December 30

Search for:

```text
Meta drops appeal against Italy's privacy fine
```

Or select **Dec 30 source tracing**. The bundled example documents the path from the Italian privacy authority to Reuters and two wire-service republications.

```mermaid
flowchart TD
    A[Garante Privacy: regulator announcement] --> B[Reuters reporting]
    B --> C[AOL syndication]
    B --> D[MarketScreener syndication]
```

[Regulator announcement](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/10343332) · [Reuters article](https://www.reuters.com/technology/meta-drops-appeal-against-25-million-fine-italy-election-data-collection-2026-12-30/)

The documented Meta family has four records and three attribution links. The Ford case in the same demonstration explicitly leaves the original company statement unresolved because its direct URL was not retrieved.

### 2. US employment reporting

Select **Jobs report example** to inspect 11 records from two reporting families. Compare the BLS total nonfarm payroll estimate and the ADP private employment estimate. Distinct populations mean their numbers need not directly confirm or contradict one another.

### 3. Explore a live topic

Try `NASA Artemis`, `artificial intelligence research`, or any topical search phrase. Change the scope between Everything, News, Research and Official sources. Inspect direct sources and provider errors before drawing conclusions.

## Technical methodology

1. **Query normalization:** bound the phrase and cutoff, send only to fixed public search endpoints.
2. **Retrieval:** run configured providers concurrently and retrieve matching archive records through SQLite FTS5.
3. **Deduplication:** normalize URLs and strip common tracking parameters.
4. **Ranking:** score lexical query overlap and date metadata.
5. **Trace:** connect explicit source references and shared source identifiers.
6. **Compare:** calculate TF-IDF cosine similarity; only sufficiently similar records create inferred links.
7. **Group:** compute connected components and choose a representative using documented links, primary-document status and available dates.
8. **Review:** show the graph, timeline and evidence brief without treating similarity or chronology as proof of copying direction or truth.

A source family is a **candidate dependency group**, not a calibrated probability of factual accuracy. Multiple results about the same event may be genuinely independent. The earliest retrieved result is not necessarily the first published report. Unknown dates cannot substantiate a historical cutoff.

### Optional neural pipeline

The original local implementation adds MiniLM-L6-v2 384-dimensional embeddings, a precomputed vector index, DeBERTa-v3-xsmall NLI, Qwen2.5-0.5B Instruct Q4 generation, and bounded research-agent workflows. It distinguishes unsupported generated drafts from checked summaries and retains evidence links. See [the local AI guide](V2-LOCAL-AI.md) and pinned model manifests for details.

## Getting started

### Prerequisites

- Python 3.12 recommended
- SQLite with FTS5 support
- Internet access for live queries; saved examples work offline

### Search studio

```bash
python studio_server.py
```

Open [http://localhost:8765](http://localhost:8765) in a browser. From PyCharm, run `studio_server.py`. Use `HOST=127.0.0.1` if you want the server available only on your own machine.

### Local generative research

```bash
python main.py
```

The launcher installs pinned CPU dependencies into a private environment and downloads about 913 MB of model files on first setup. No GPU is required. Use `python main.py --archive-only` to run the original archive mode without neural model setup. The local AI workflow requires the full data and model-index files.

### Deployment

The public studio is live at [echoorigin-ai.onrender.com](https://echoorigin-ai.onrender.com). The initial Render deployment, health endpoint, archived evidence case and a real NASA Artemis search have been verified. Free hosting may incur cold starts, limited capacity and provider network restrictions; it does not run the optional neural models.

## Project structure

```text
EchoOrigin-AI/
├── studio/             # Search-first HTML, CSS and JS interface
├── studio_server.py    # Public WSGI API and server
├── discovery.py        # Multi-provider search and source-family graph
├── data/               # Bundled archive, reviewed cases and model indexes
├── engine.py           # SQLite FTS5 and legacy source graph
├── main.py             # Original local neural application
├── agents.py           # Bounded research task orchestration
├── research.py         # Retrieval and claim checking
├── neural.py           # ONNX model runtime
├── models.json         # Pinned model resources
├── web/                # Original local AI interface
├── tests/              # Automated validation
├── render.yaml         # Free-plan deployment configuration
└── V2-LOCAL-AI.md      # Detailed original local workflow
```

## Testing and evaluation

```bash
python -m unittest discover -v
node --check studio/studio.js
python -m compileall -q discovery.py studio_server.py
```

The most recent development run completed **31 tests: 26 passed, 5 optional neural-model tests skipped**. Tests cover date boundaries, explicit references, shared assets, graph grouping, duplicate detection, RSS validation, source failures, import validation and archived examples. The live provider smoke test returned usable Google News, Bing, Federal Register, Crossref and Wikipedia results; GDELT returned an HTTP error.

Enable optional neural inference tests only after downloading the specified models:

```bash
ECHO_AI_TESTS=1 python -m unittest discover -v
```

The legacy `evaluate.py` measures duplicate alignment on 47 paired federal summaries. That limited benchmark does not establish accuracy on general news. Hosted API smoke tests passed. Browser-level UI verification and a representative labeled source-independence benchmark remain future work.

## Privacy and responsible use

- Search phrases are transmitted to the selected public search providers; avoid confidential or personally sensitive queries.
- Imported evidence stays in the active request and result; exported reports are user-controlled files.
- The public studio uses fixed provider endpoints, bounded responses and concurrency limits; it does not fetch arbitrary submitted URLs.
- Source availability, date precision, metadata completeness and publication independence vary.
- Use original publications for consequential conclusions. A documented attribution link can establish a reference relationship, not necessarily the truth of a claim.

## Author

**Sachet Sandeep Utekar** - [GitHub](https://github.com/sachetutekar)


### Source access

The original implementation is maintained privately by Sachet Sandeep Utekar. The public documentation, data, architecture and live demo are available for evaluation. Original application source is not licensed for redistribution by this showcase. Third-party data and other material remain governed by their own applicable licenses.
