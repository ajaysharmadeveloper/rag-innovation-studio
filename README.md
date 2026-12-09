# RAG Innovation Studio

**Building Knowledge-Grounded AI Assistants** · a two-day hands-on workshop

Thursday 17 and Friday 18 December 2026 · 10:00 AM – 4:00 PM
Trainers: Ajay Kumar Sharma and Bhuvnesh Mathur (XpertsTech Solution)

This repository is your starter kit: setup, document sets and notebooks with headings and empty ✍️ cells. **You write the code yourself**, step by step, as the trainer goes through the slides. Over two days you build an AI assistant that answers questions from your own documents, cites its sources, says "I don't know" when the answer is not there, and is measured with real numbers.

**What we build: the College Admission & Placement Helpdesk.** One assistant grows step by step through every notebook. Students ask it about admission rules, fees, eligibility, placement rules and company criteria; it answers from the college's PDFs with the page it used, and says "I don't know" when the PDFs do not cover the question.

```text
"Can a BCA student sit for the Kavachin Security Labs drive?"
→ "No. Only B.Tech CSE and IT students are eligible [company_criteria.pdf, p.2]."
```

```text
INDEXING (once)   Documents → Load → Chunk → Embed → Store in Vector DB
QUERY (each ask)  Question → Embed → Retrieve top-k → Re-rank → Prompt + Context → LLM → Answer + Citations
```

---

## What you will be able to do

1. Explain why LLMs hallucinate and how RAG grounds answers in trusted knowledge.
2. Ingest and chunk documents (PDF, web, notes) using effective chunking strategies.
3. Create embeddings and store and search them in a vector database.
4. Build retrieval with metadata filters, hybrid search and re-ranking.
5. Generate grounded answers with source citations using the OpenAI API.
6. Evaluate RAG quality: retrieval accuracy, groundedness and answer relevance.
7. Deliver a working knowledge-grounded AI assistant as a capstone project.

---

## Repository layout

```text
rag-innovation-studio/
│
├── 00-setup-check.ipynb                   # pre-work: run before Day 1
│
├── day-1/
│   ├── 01-llm-recap-hallucination.ipynb
│   ├── 02-document-ingestion.ipynb
│   ├── 03-chunking-strategies.ipynb
│   ├── 04-embeddings.ipynb
│   ├── 05-vector-database.ipynb
│   └── 06-lab-first-retrieval-pipeline.ipynb
│
├── day-2/
│   ├── 07-advanced-retrieval.ipynb        # filters, hybrid, re-ranking
│   ├── 08-grounded-generation.ipynb       # citations, "I don't know"
│   ├── 09-rag-evaluation.ipynb
│   ├── 10-pinecone-demo.ipynb             # trainer demo, end of Day 2
│   └── 11-langchain-version.ipynb         # take-home: same pipeline in LangChain
│
├── capstone/
│   ├── starter.ipynb
│   ├── test-questions.csv
│   └── documents/
│       ├── campus/                        # Helpdesk: admission, fees, placement, company criteria, handbook, exam, hostel
│       └── industry/                      # product FAQ, HR policy, support docs
│
├── data/
│   ├── sample.pdf
│   ├── sample-webpage.html
│   └── sample-notes.md
│
├── resources/
│   ├── slides/
│   ├── screenshots/
│   └── backup/                            # pre-built vector index
│
├── .env.example
├── requirements.txt
└── README.md
```

---

## Before Day 1: setup guide

There is no installation time in the schedule, so please finish this **before Thursday 17 December**.

### 1. Install the tools

| Tool | Get it at |
|---|---|
| Python 3.10 or newer | [python.org](https://www.python.org/downloads/) |
| Jupyter Notebook (or VS Code with the Python and Jupyter extensions) | [jupyter.org](https://jupyter.org/install) · [code.visualstudio.com](https://code.visualstudio.com/) |
| Git | [git-scm.com](https://git-scm.com/downloads) |
| Google Colab (backup, browser only) | [colab.research.google.com](https://colab.research.google.com/) |

### 2. Get the code and install the libraries

```bash
git clone https://github.com/ajaysharmadeveloper/rag-innovation-studio.git
```

```bash
cd rag-innovation-studio
```

```bash
python -m venv .venv
```

Activate it: `source .venv/bin/activate` on macOS / Linux, or `.venv\Scripts\activate` on Windows.

```bash
pip install -r requirements.txt
```

### 3. Add your OpenAI API key

Copy `.env.example` to `.env` and paste your key after `OPENAI_API_KEY=`. The notebooks read it from the environment.

- Never commit `.env` (it is already in `.gitignore`).
- Never print your key in a notebook or show it on a shared screen.

### 4. Run the setup check

Open `00-setup-check.ipynb` and run all cells. Every step should print ✅. It also downloads the small re-ranking model (about 90 MB) so you don't need to download it on the college Wi-Fi.

### If your local setup fails: use Google Colab

1. Upload the repository folder to your Google Drive, or open a notebook directly in Colab.
2. Run the `%pip install` cell at the top of `00-setup-check.ipynb`.
3. Add `OPENAI_API_KEY` under the 🔑 **Secrets** tab and run the Colab line in the key cell.

---

## Workshop schedule and notebooks

### Day 1 · Thursday 17 December 2026 · RAG foundations: from documents to vectors

| Time | Session | Notebook |
|---|---|---|
| 10:00–10:15 | Welcome, setup check & studio overview | `00-setup-check` |
| 10:15–10:45 | LLM essentials recap & why LLMs hallucinate | `01-llm-recap-hallucination` |
| 10:45–11:15 | How RAG works: architecture & real-world use cases | (slides) |
| 11:15–11:30 | Tea break | |
| 11:30–12:15 | Document ingestion: PDF, web & notes | `02-document-ingestion` |
| 12:15–1:00 | Chunking strategies + lab | `03-chunking-strategies` |
| 1:00–1:45 | Lunch | |
| 1:45–2:30 | Embeddings & semantic similarity + lab | `04-embeddings` |
| 2:30–3:15 | Vector databases + lab | `05-vector-database` |
| 3:15–3:50 | Day 1 lab: your first retrieval pipeline | `06-lab-first-retrieval-pipeline` |
| 3:50–4:00 | Day 1 recap & Q&A | |

### Day 2 · Friday 18 December 2026 · Advanced retrieval, grounded generation, evaluation & capstone

| Time | Session | Notebook |
|---|---|---|
| 10:00–10:15 | Day 1 recap (interactive) | |
| 10:15–11:15 | Advanced retrieval: metadata filters, hybrid search & re-ranking + lab | `07-advanced-retrieval` |
| 11:15–11:30 | Tea break | |
| 11:30–12:15 | Grounded generation with citations + lab | `08-grounded-generation` |
| 12:15–1:00 | Evaluating RAG quality + lab | `09-rag-evaluation` |
| 1:00–1:45 | Lunch | |
| 1:45–2:00 | Capstone brief, use cases & team formation | |
| 2:00–3:20 | Capstone lab: knowledge-grounded AI assistant | `capstone/starter` |
| 3:20–3:45 | Team demos | |
| 3:45–4:00 | From ChromaDB to Pinecone (trainer demo), beyond RAG & closing | `10-pinecone-demo`, `11-langchain-version` |

### Following along with the slides

The slides and the notebooks move together. The trainer tells you which notebook and which steps to open at each point. The step numbers are the numbered headings in each notebook.

### How every notebook is laid out

Cells marked **✍️ YOUR CODE** are empty: you type the code as the trainer shows it on the slide or the projector. Each one lists the functions and variables it must create, so the later cells and the checkpoint work. Setup cells and cells marked **PROVIDED** are ready to run.


1. What this notebook teaches
2. Setup cell: imports and config (the API key comes from the environment)
3. Small, numbered steps, one idea per cell
4. 🔁 **TRY THIS**: the parameter to change in the lab
5. ✅ **Checkpoint**: the expected result, so you can check yourself

Run the cells from top to bottom as you fill them in.

---

## Stack

| Stage | Library |
|---|---|
| LLM and embeddings | `openai` (chat model `gpt-4o-mini`, embeddings `text-embedding-3-small`) |
| Ingestion | `pypdf`, `requests`, `beautifulsoup4` |
| Chunking | plain Python, `langchain-text-splitters` |
| Similarity | `numpy` |
| Vector database | `chromadb` (all labs) · `pinecone` (trainer demo only) |
| Hybrid search | `rank-bm25` |
| Re-ranking | `sentence-transformers` CrossEncoder (`cross-encoder/ms-marco-MiniLM-L-6-v2`) |
| Evaluation | `pandas`, LLM-as-judge |
| Capstone UI (bonus) | `gradio` |

In the core notebooks (01–09) you write plain Python, so every RAG stage is visible in a few lines. Notebook 11 shows the same pipeline in LangChain.

---

## Capstone: Knowledge-Grounded AI Assistant

Teams of 3–4 pick a track and build an assistant in `capstone/starter.ipynb`.

| Track | Assistant | Documents |
|---|---|---|
| Campus | College Admission & Placement Helpdesk (the one you built since Day 1) | admission rules, fee structure, placement policy, company criteria, student handbook, exam rules, hostel rules |
| Industry | NimbusSoft help assistant | product FAQ, support docs, HR policy |

**Minimum requirements:** ingestion with metadata, a chosen chunking strategy (and why), embeddings + vector DB, retrieval with at least one of metadata filter / hybrid search / re-ranking, grounded answers with citations, "I don't know" for out-of-scope questions, and evaluation on 5–10 test questions (hit@k + groundedness).

**Bonus:** chat UI, chat history, streaming, and a before/after evaluation table.

**Demo (3–4 minutes):** use case → pipeline choices → live question with citation → out-of-scope question → evaluation numbers → one thing that improved the score.

The documents in `capstone/documents/` and `data/` describe a fictional college (Example Institute of Technology), the fictional companies on its placement list, and a fictional company (NimbusSoft). They were written for practice; any resemblance to real rules is coincidence.

---

## If something goes wrong

| Problem | What to do |
|---|---|
| Local Python breaks | Open the same notebook in Google Colab, or pair with a neighbour |
| OpenAI API slow or rate-limited | Load the pre-built index from `resources/backup/` (step 4b in notebook 06) |
| A cell fails in the capstone | Read the error → check the checkpoint cell → compare with your notebooks 06–09 → ask the trainer |

---

## For trainers

- Keep the full reference notebooks on the trainer laptop only. Run them top to bottom and save a copy **with outputs** in `resources/backup/`.
- Build the backup vector index with the last cell of `06-lab-first-retrieval-pipeline.ipynb`.
- Create the Pinecone index and upload the campus vectors with Part A of `10-pinecone-demo.ipynb` before the workshop. Set `PINECONE_API_KEY` on the trainer machine only.
- Check the current OpenAI model names and set a monthly spend limit on the account before sharing any key.
- Keep slides, the trainer script and the reference notebooks in `resources/` on the trainer laptop. Git ignores them. Backup screenshots go in `resources/screenshots/`.

---

> You don't need to memorise every library from this studio. Remember the pipeline, and remember to measure.
