# Agentic Research Paper Intelligence System

**Repo:** [https://github.com/Rudranil-Datta/agentic-research-paper-intelligence-system.git](https://github.com/Rudranil-Datta/agentic-research-paper-intelligence-system.git)

Internship-style project that helps you explore ML research papers using semantic search and a small tool-using LLM agent.

---

## Objective

Build a practical assistant that can:

- find relevant papers from an ML arXiv abstract corpus
- summarize retrieved abstracts
- extract keywords
- optionally compare two topics/papers
- answer natural-language questions by choosing tools (agentic flow)

The goal is a working end-to-end demo, not a production search engine.

---

## Scope

**In scope**

- ~15,000 papers from `CShorten/ML-Arxiv-Papers` (title + abstract)
- Dense retrieval with MiniLM embeddings + FAISS
- Abstract summarization (BART)
- Keyword extraction (KeyBERT)
- Groq-backed LangChain / LangGraph agent with tools
- Notebook-first pipeline (`nlp (1).ipynb`)
- Local Gradio demo UI
- Summary caching for faster repeat searches
- Small retrieval mini-eval in the notebook

**Out of scope (for now)**

- Full-text PDF parsing
- Hybrid BM25 + dense retrieval
- Large multi-agent debate systems
- Cloud deployment / auth

---

## Features

| Feature | Description |
|---|---|
| Semantic search | Query → MiniLM embedding → FAISS top-k papers |
| Summarization | BART summaries of retrieved abstracts |
| Keywords | KeyBERT keyphrases from a title/abstract/query |
| Paper compare | Nearest papers for two queries + LLM comparison |
| Query refine | Light rewrite of vague user questions before search |
| Research agent | Multi-step tool calling (refine → search → keywords / compare) |
| Writer pass | Second LLM step that formats grounded final answers |
| Gradio UI | Browser demo with modes: Auto / Search / Keywords / Compare |
| Summary cache | BART summaries cached by paper id (`summary_cache.json`) |
| Mini eval | 10-query FAISS check with manual top-5 relevance labels |

---

## Tech stack

| Layer | Choice |
|---|---|
| Language | Python 3.10+ |
| Data | Hugging Face `datasets`, pandas |
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`) |
| Vector index | FAISS (`IndexFlatIP`, L2-normalized = cosine) |
| Summarization | Hugging Face Transformers + `facebook/bart-large-cnn` |
| Keywords | KeyBERT |
| Agent / LLM | LangChain, LangGraph, Groq (`llama-3.1-8b-instant`) |
| Config | `python-dotenv` (`.env`) |
| UI | Gradio |
| Notebook | Jupyter / VS Code / Cursor |

Main logic lives in the notebook (by design). Supporting files:

- `requirements.txt` — dependencies
- `paper_faiss.index`, `paper_embeddings.npy` — precomputed retrieval artifacts
- `.env.example` — API key template
- `summary_cache.json` — created at runtime when summaries are cached (gitignored)

---

## What was implemented later

After the original Colab exploration notebook, these **new features / tech / improvements** were added:

1. **Local project setup** — `requirements.txt`, venv-based install, `.env` / `.env.example`, `.gitignore`, README
2. **Local Demo section** — end-to-end local pipeline in the notebook (dotenv, FAISS load, clean tools)
3. **Agentic research flow** — multi-tool Research agent + Writer pass for grounded final answers
4. **New tools** — `refine_query`, `search_and_summarize`, `extract_keywords`, `compare_papers`
5. **Gradio UI** — interactive demo (Auto / Search / Keywords / Compare); opens during Local Demo / Run All
6. **Summary cache** — reuse BART summaries by paper id (`summary_cache.json`) for faster repeat search
7. **Mini eval** — 10-query FAISS smoke check with a manual relevance table in the notebook

The early exploratory cells remain in the notebook so the learning path stays visible.

---

## Clone from GitHub

```bash
git clone https://github.com/Rudranil-Datta/agentic-research-paper-intelligence-system.git
cd agentic-research-paper-intelligence-system
```

---

## Local install (macOS)

Needs **Python 3.10+** (3.10/3.11 recommended).

```bash
# create + activate venv
python3.10 -m venv .venv
# if python3.10 is not found, try: python3 -m venv .venv
source .venv/bin/activate

python -m pip install -U pip
pip install -r requirements.txt

# API key
cp .env.example .env
# edit .env and set: GROQ_API_KEY=your_key_here

# optional: Jupyter kernel
python -m ipykernel install --user --name=arpis --display-name="Python (arpis .venv)"
```

Get a Groq key from [https://console.groq.com/](https://console.groq.com/).

---

## Local install (Windows)

Use **PowerShell** or **Command Prompt**. Python 3.10+ from [python.org](https://www.python.org/downloads/) (enable “Add Python to PATH”).

```powershell
git clone https://github.com/Rudranil-Datta/agentic-research-paper-intelligence-system.git
cd agentic-research-paper-intelligence-system

py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -U pip
pip install -r requirements.txt

copy .env.example .env
# edit .env and set GROQ_API_KEY=your_key_here

python -m ipykernel install --user --name=arpis --display-name="Python (arpis .venv)"
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Then activate again with `.\.venv\Scripts\Activate.ps1`.  
In **cmd.exe**, use: `.\.venv\Scripts\activate.bat`

---

## Run the notebook

1. Open the repo folder in VS Code / Cursor / Jupyter.
2. Open `nlp (1).ipynb`.
3. Select kernel **Python (arpis .venv)**.
4. Prefer the **Local Demo** section (faster), or use **Run All**.
5. On Local Demo / Run All, **Gradio launches in section 6** (before the canned agent demos). A browser tab may open; otherwise use the local URL in the cell output (usually `http://127.0.0.1:7860`).

Make sure these files are in the repo root:

- `paper_faiss.index`
- `paper_embeddings.npy`
- `.env` (with your key)

First run may download Hugging Face models/dataset (needs network + disk).

---

## Local Gradio demo (steps + tips)

### Steps

1. Activate the venv (macOS: `source .venv/bin/activate` / Windows: `.\.venv\Scripts\Activate.ps1`).
2. Open `nlp (1).ipynb` with the project kernel.
3. Run Local Demo through **models → tools → pipeline helpers → Gradio** (section 6).
4. Open the Gradio URL if the browser did not open automatically.
5. Choose a mode and enter a query.

**Modes**

- `Keywords` — fastest check (good first test)
- `Search` — FAISS + BART summaries (slower on CPU; uses summary cache on repeats)
- `Compare` — two-topic comparison via tools
- `Auto` — agent may chain tools (more Groq calls)

### Example queries

- Keywords: `Deep Learning for Medical Image Reconstruction`
- Search: `deep learning for medical image analysis`
- Auto: `Find papers on Vision Transformers for medical imaging and give keywords for the top result`

### Tips

- Start with **Keywords** mode before Search/Auto.
- Free Groq tiers can return **429 Too Many Requests** — wait a minute and retry; don’t spam Auto.
- Repeat Search queries should get faster after summaries are written to `summary_cache.json`.
- Keep `k` small (demo uses `k=3`) so BART stays usable on CPU.
- Always run from the **repo root** so `.env` and FAISS files resolve correctly.
- Section 8 in the notebook has the **mini eval** (FAISS top-5 titles + labeled table).

---

## Project layout

```text
.
├── nlp (1).ipynb              # main pipeline + Local Demo + Gradio + mini eval
├── paper_faiss.index          # precomputed FAISS index
├── paper_embeddings.npy       # precomputed embeddings
├── requirements.txt
├── .env.example
├── .gitignore
├── analysis.md
└── README.md
```

---

## Limitations

- Index covers a **15k subset**, not the full arXiv dump.
- Summaries are abstract-level only (no full PDF).
- Newer topics (e.g. some ViT/BERT queries) may look weak depending on what’s in the subset — see the mini-eval table in the notebook.
- Agent quality depends on Groq availability / rate limits.
- NER exploration in early notebook cells is not part of the main agent tools.
