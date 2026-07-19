# Agentic Research Paper Intelligence System

Internship-style prototype: search ML arXiv abstracts with embeddings + FAISS, summarize hits, extract keywords, and answer questions through a Groq-backed LangChain agent.

Most of the exploratory work lives in `nlp (1).ipynb` (originally Colab). The last section of that notebook is the **Local Demo** path meant for running here with a venv.

## What it does

1. Loads ~15k papers from `CShorten/ML-Arxiv-Papers`
2. Uses MiniLM embeddings + a prebuilt FAISS index (`paper_faiss.index`, `paper_embeddings.npy`)
3. Tools: refine query, search+summarize (BART), keywords (KeyBERT), compare papers
4. Research agent (multi-step tool use) + a short Writer pass for the final answer
5. Optional Gradio UI in the notebook

## Setup

```bash
# from repo root
/opt/homebrew/bin/python3.10 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt

# put your key in .env
cp .env.example .env
# edit .env and set GROQ_API_KEY=...
```

Register the kernel (once):

```bash
python -m ipykernel install --user --name=arpis --display-name="Python (arpis .venv)"
```

Open `nlp (1).ipynb`, pick **Python (arpis .venv)**, then run from the **Local Demo** section (or Run All if you want the full history — slower).

## Demo queries

- Search: `deep learning for medical image analysis`
- Keywords: `Deep Learning for Medical Image Reconstruction`
- Multi-step: `Find papers on Vision Transformers for medical imaging and give keywords for the top result`

## Notes / limitations

- Free Groq tiers can return **429** if you spam agent calls — wait a bit and retry.
- Summarization uses BART locally; `k=3` keeps it usable on CPU.
- Old `!pip` cells in the notebook are commented out; install via `requirements.txt` instead.
- Colab `userdata` cells are only for the original Colab path — local runs should use `.env`.

## Layout

```
.
├── nlp (1).ipynb          # main pipeline + demos
├── paper_faiss.index      # precomputed FAISS index
├── paper_embeddings.npy   # precomputed embeddings
├── requirements.txt
├── .env.example
├── analysis.md
└── README.md
```
