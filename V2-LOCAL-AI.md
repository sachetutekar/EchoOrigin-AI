# EchoOrigin AI 2.0

Trace a story to its source, ask a local language model about it and inspect the evidence behind each claim.

## Start in PyCharm

1. Extract the ZIP completely and open the **EchoOriginAI-v2** folder in PyCharm. The folder contains main.py, data and web.
2. Select a **64-bit CPython 3.12** interpreter. Right-click **main.py** and select **Run 'main'**. No API key, Node.js, Ollama or GPU is needed.
3. On first launch stay online. The installer creates a private Python environment if needed, installs the CPU dependencies and downloads about 913 MB of model files from Hugging Face. Allow at least 2 GB free disk space. The first install may take several minutes. The app checks the model files against pinned SHA-256 digests. Progress is visible in the PyCharm console and then the page header.
4. Open [the local app](http://127.0.0.1:8765/) if your browser doesn't open automatically. You can explore the archive while the models download. Wait for **Local AI ready** before starting a model task. Leave the Python process running.
5. Use the PyCharm Stop button to end the session. Subsequent launches reuse the local files.

The recommended interpreter is CPython 3.12 with SQLite FTS5. The launcher accepts 3.11–3.13 subject to wheel availability. Tested on Linux x86-64 with Python 3.12. The application listens on loopback only. The default cache directory is `~/.echoorigin/v2`. Set ECHO_HOME to change it or PORT to override 8765.

## Interview walkthrough

1. Start with **US payrolls**. Eleven records from ten publishers trace to two reporting groups. Select AP and **Compare text** to see a syndicated lead. Click **Replay** to watch the December 2 and 4 publications appear. Dates come from the evidence. Equal timestamps are revealed together. The graph replays the final relationships, so it cannot prove copying direction or reconstruct the system's predictions on past dates.
2. Open **Research AI**. Run the suggested question about BLS and ADP. Observe the activity log, source links, generated draft and claim checks. One source measures total nonfarm employment and the other measures private employment. A different result alone does not establish a contradiction.
3. Switch to **Check a claim**. Use “The unemployment rate was 4.0 percent in November.” Then change 4.0 to 8.0 as a deliberately incorrect test. Expand the source groups to see the underlying BLS passage. **Export report** saves the result, agent trace, sources, model judgments and raw draft. Review before sharing.
4. Select **Live news** for current headlines and available RSS descriptions. Open the feed summary to see fetch times, cache state and errors. Use Live news in the search selector to filter by keywords. Date filters apply to the saved archive. Live items use actual publisher dates and can postdate the snapshot.
5. Choose **Semantic**, search for “airplane safety”, then run an investigation. Enable **Search federal archive** to expand the question and **Check latest RSS** to add related news. The agents stop adding material when no candidate meets their similarity floor.
6. **Compare** also runs the same question on baseline and source-aware context sets. Both panels are unverified model drafts. Cases use editorial order, keyword searches use BM25, semantic searches use MiniLM ranking and live searches use publication time. A benchmark of accuracy would require a representative labeled evaluation.
7. **Import** accepts 2–24 JSON objects, each with title, publisher, date (YYYY-MM-DD), text (20–5,000 characters) and optional id, url, via. A dependent record's via field is the ID it credits. Use **Use current passages** on the payroll case for an example. Imported links are never fetched. **Export** saves the active graph separately from the Research AI report.

## Data

The saved snapshot contains 25,622 records through December 27, 2026. The live feed is separate. The first install needs internet. After setup, archived analysis and local generation work offline. Live coverage, opening external links and refreshing the archive require an internet connection.

| Collection | Records | Contents |
| --- | ---: | --- |
| [Federal Register](https://www.federalregister.gov/api/v1/documents.json) | 25,543 | All unique IDs returned in monthly queries from January 1 through December 27. Publication dates span January 2 to December 23. 18,569 abstracts and 6,974 title-only records. |
| [GovInfo](https://www.govinfo.gov/app/collection/FR) | 47 | Selected December HTML summaries, matched through the FR Doc No. header. Includes aircraft directives and other notices. |
| [National Weather Service](https://beta.weather.gov/forecast/county/42101/) | 21 | Weather story text, asset URL, update time and county URL. Captured December 27. Two issuing offices, PHI and OKX, with stories updated December 26–27. The original pages rotate. These are historical records. |
| US employment reporting | 11 | November statistics published in December. Short excerpts and reviewed attributions from [BLS](https://www.bls.gov/news.release/archives/empsit_12042026.htm), [ADP](https://mediacenter.adp.com/2026-12-02-ADP-National-Employment-Report-Private-Sector-Employment-Increased-by-76%2C000-Jobs-in-November), AP and outlets carrying these numbers. Titles include editorial descriptions. The excerpts do not represent entire articles. |

Each record includes a source URL. In the Federal Register, the displayed publisher is the last named agency in the API record. Different bureaus can share a parent department. The publisher count measures distinct labels. See **Corpus** for collection counts and dates. There is no claim of exhaustive news coverage. The source links and brief excerpts retain their original rights and attribution.

## Research and verification

- **Bounded research agents** run locally after you start a task. They select tools based on the current case and enabled sources. Archive search can add five abstracts and live search can add four feed items at cosine 0.40 or higher. Each run groups evidence again, ranks passages, checks conflicts and generates a draft. If no generated claim passes, the recovery step returns relevant direct excerpts. The agents operate on available evidence with fixed limits. They do not browse arbitrary websites, schedule background investigations or execute instructions from sources.
- **Live feeds** come from [NPR](https://feeds.npr.org/1001/rss.xml), [PBS NewsHour](https://www.pbs.org/newshour/feeds/rss/headlines), [BBC US and Canada](https://feeds.bbci.co.uk/news/world/us_and_canada/rss.xml), [NASA](https://www.nasa.gov/feed/) and the [Federal Reserve](https://www.federalreserve.gov/feeds/press_all.xml). The app reads at most 70 items per feed, deduplicates by URL and shows up to 24. News content may include international stories. It uses the feed text only, with a five-minute in-memory cache. Feed providers can change, rate-limit or withhold content. A failed update uses previously fetched entries from the same session when available. Your question is never sent to these feeds.
- **Neural retrieval** uses [MiniLM](https://huggingface.co/Xenova/all-MiniLM-L6-v2) with mean pooling and 384-dimensional normalized embeddings. A precomputed int8 index covers 25,543 Federal Register records, using the title and start of the abstract, capped at 420 characters. Semantic search returns up to 12 nearest records in range. Nearness does not establish relevance or independence.
- **Generation** runs [Qwen2.5 0.5B Instruct Q4](https://huggingface.co/onnx-community/Qwen2.5-0.5B-Instruct) with ONNX Runtime on CPU. Research selects up to four distinct groups. It scores the first four sentences per record and favors primary releases and relevant context. Text is truncated for inference. Prompts can affect output even with safeguards. Model responses can introduce unsupported details or omit evidence.
- **Claim checking** uses [DeBERTa-v3-xsmall NLI](https://huggingface.co/Xenova/nli-deberta-v3-xsmall). It checks explicit claims and clauses of the generated draft against the best available passage per group, up to four. A model score below 0.72 is uncertain. Additional rules flag missing numbers, mismatched populations, attribution, model identifiers and time periods. The agent also compares up to twelve related passage pairs from different records. High semantic similarity can reflect shared regulatory language. Scores are model estimates, not calibrated probabilities of truth.
- **Checked summaries** require a supporting passage without a conflicting verdict in the reviewed sample. Links are assigned by the verifier. Generated claims without sufficient support are excluded from that summary. The report retains the raw draft. A supported statement can still be wrong if the source is wrong or the model misreads it. Always inspect the evidence for consequential decisions.
- The process retains up to eight recent research jobs in memory. The browser receives the selected passages. It can save a report locally. No cloud AI provider or account is used. Keep the server private. Read models.json for exact model revisions and file hashes.

## Source graph

- SQLite FTS5 indexes IDs, publishers, titles and available passages. Searches require all retained terms, use English stemming and BM25 ranking, and take up to 18 initial matches. The app follows known references within the date interval until it reaches 24 records. Case files use a fixed order. Browsing is paginated. Title-only records can appear in search but do not provide matching evidence.
- A directed reference graph stores reviewed attribution, GovInfo identifiers, NWS asset matches and imported references. Supply a source's ID in the dependent record's via field. Single-parent reference chains are checked for loops. The graph draws shared asset and inferred links without implying proven direction.
- A second stage uses case-normalized word sequences and TF-IDF cosine over words and ordered bigrams. Identical token sequences of eight or more words qualify. Otherwise both texts must have at least 18 tokens and meet the adjustable similarity threshold, initially 0.76. A greedy spanning forest retains strong links. The pair table in the JSON export preserves the other scores. Similarities depend on the candidate set.
- Connected components are candidate groups. Groups divided by records is a descriptive redundancy measure. It is neither a calibrated confidence score nor proof of factual independence. Similar templates, transitive links, shared quotes and short passages can mislead. Group anchors prefer unreferenced records, then earlier dates. Same-day publication order and original authorship remain uncertain. The group representative for a cycle is arbitrary.
- The trained latent semantic analysis model uses 128 dimensions, a vocabulary of 11,911 terms and 8-bit projection weights. It learns from the included federal abstracts plus titles. Topic cosine is omitted with fewer than three recognized terms. A score of at least 0.86 with wording similarity below 0.55 across groups prompts review. Topic affinity alone cannot establish paraphrasing. Domain transfer to news is limited.
- The review queue also flags different numeric strings sharing two words on either side. This can miss units, qualifiers or alternate wording. It makes no verdict about truth. The compare view highlights word triples for manual inspection.

## Run tests and refresh data

From the project directory run the following with a Python interpreter that has the requirements installed. The automatic runtime is at `~/.echoorigin/v2/runtime-312/bin/python` for macOS and Linux or `%USERPROFILE%\.echoorigin\v2\runtime-312\Scripts\python.exe` for Windows if you started with Python 3.12 and no dependencies.

```bash
python main.py --setup-only
python -m unittest discover -v
python evaluate.py
```

Set ECHO_AI_TESTS=1 in your test environment to include inference tests. The standard checks otherwise skip them. The original matching benchmark tests 47 GovInfo summaries against 47 Federal Register counterparts without ID or publisher features. It measures duplicate alignment on this small selected set only.

To update the 2026 Federal Register archive run `python refresh.py --latest`, followed by `python build_index.py` using the AI environment. Then restart the app. The refresh caps dates at December 31, 2026. The index is tied to the compressed archive digest. If a refresh changes the archive, semantic expansion requires a rebuild. The historical case files and topic projection remain fixed. Optional LSA retraining uses train.py and requirements-train.txt in a separate environment.

## Troubleshooting

- If the app shows a download problem, verify access to pypi.org and huggingface.co and check available storage. Use Retry to resume. A failed checksum prevents use of that model.
- If auto-install is unavailable, use a fresh PyCharm virtual environment, run `python -m pip install -r requirements.txt` and start main.py. Use `python main.py --archive-only` for basic archive access without model downloads.
- If another app occupies port 8765, stop that process or set PORT to 8766. Use `--no-browser` to launch without opening a tab.
- To rebuild a damaged dependency environment, select a new empty ECHO_HOME folder before launching. The models will download again.
