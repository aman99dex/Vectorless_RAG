# PageIndex — Vectorless RAG

A reasoning-based Retrieval-Augmented Generation (RAG) system that eliminates the need for vector databases and document chunking. Instead of embedding-based similarity search, PageIndex uses an LLM to reason over a hierarchical tree structure of the document to retrieve the most relevant sections.

## Key Concept

| Traditional RAG | PageIndex RAG |
|---------------|---------------|
| Chunk → Embed → Cosine Similarity → Retrieve | Build Tree → LLM Reasons → Retrieve Exact Sections |

**The problem with vector RAG:** `Similarity ≠ Relevance`

A chunk about "market conditions" may score higher than the actual answer section just because it shares more words with your query. PageIndex solves this by having an LLM intelligently navigate the document structure like a human expert scanning a Table of Contents.

## Features

- **No Vector Database Required** — Eliminates embedding costs and storage
- **No Chunking** — Respects natural document boundaries (chapters, sections, paragraphs)
- **Traceable Results** — Every answer cites exact section titles and page numbers
- **Expert-Guided Retrieval** — Inject domain rules to guide the LLM's reasoning
- **Hierarchical Tree Structure** — Document structure is preserved and utilized
- **Cloud or Self-Hosted** — Use PageIndex API or run the open-source pipeline locally

## How It Works

### 1. Document Upload & Indexing
```python
result = pi_client.submit_document("./document.pdf")
doc_id = result["doc_id"]
```

PageIndex uses an LLM to read the document structure and builds a hierarchical tree index (like a smart Table of Contents).

### 2. Tree Structure Example
```
Document
├── Introduction (pages 1-3)
│   └── Background (pages 1-2)
├── Financial Stability (pages 21-31)
│   ├── Monitoring Vulnerabilities (pages 22-28)
│   └── International Cooperation (pages 28-31)
└── Conclusion (pages 45-47)
```

### 3. LLM Tree Search (The Core)

Instead of similarity search:
```
query → embed → cosine_similarity(query_vec, all_chunk_vecs) → top-k chunks
```

PageIndex uses reasoning:
```
query + tree → LLM reasons → "node 0007 and 0008 contain the answer"
```

### 4. Full RAG Pipeline
1. **Tree Search** — LLM picks relevant `node_ids`
2. **Retrieve** — Fetch the actual section content from those nodes
3. **Generate** — LLM writes a grounded answer with page citations

## Installation

```bash
pip install -U pageindex openai python-dotenv
```

## Quick Start

### 1. Set Up API Keys

Create a `.env` file:
```env
PAGEINDEX_API_KEY=your_pageindex_key_here
OPENAI_API_KEY=your_openai_key_here
```

Get your API keys:
- PageIndex: https://dash.pageindex.ai/api-keys
- OpenAI: https://platform.openai.com

### 2. Initialize Clients

```python
import os
from dotenv import load_dotenv
from pageindex import PageIndexClient
from openai import OpenAI

load_dotenv()

pi_client = PageIndexClient(api_key=os.getenv("PAGEINDEX_API_KEY"))
openai_client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
```

### 3. Upload and Index a PDF

```python
# Upload your PDF
result = pi_client.submit_document("./document.pdf")
doc_id = result["doc_id"]

# Poll until processing is complete
import time
while True:
    status_result = pi_client.get_document(doc_id)
    status = status_result.get("status")
    if status == "completed":
        print("Tree index ready!")
        break
    elif status == "failed":
        print("Processing failed")
        break
    time.sleep(5)
```

### 4. Retrieve and Generate

```python
# Get the tree structure
tree_result = pi_client.get_tree(doc_id, node_summary=True)
tree = tree_result.get("result", [])

# Run vectorless RAG
answer = vectorless_rag(
    query="What are the key findings?",
    tree=tree,
    doc_id=doc_id
)
```

## Core Functions

### LLM Tree Search

```python
def llm_tree_search(query: str, tree: list, model: str = "gpt-4o") -> dict:
    """
    Sends the query + document tree to an LLM.
    Returns relevant node_ids with reasoning.
    """
    # Returns: {"thinking": "...", "node_list": ["0001", "0005"]}
```

### Generate Answer

```python
def generate_answer(query: str, nodes: list, model: str = "gpt-4o") -> str:
    """
    Takes retrieved nodes and generates a grounded answer
    with section titles and page number citations.
    """
```

### Full Pipeline

```python
def vectorless_rag(query: str, tree: list, doc_id: str) -> str:
    """
    End-to-end pipeline:
    1. Tree Search → finds relevant node_ids
    2. Node Retrieval → fetches section content
    3. Answer Generation → produces cited answer
    """
```

## Expert-Guided Retrieval

Inject domain expertise via routing rules:

```python
EXPERT_RULES = """
- EBITDA, profitability queries    → MD&A section
- Liquidity, cash flow queries     → Cash Flow Statement
- Risk factor queries              → Part I, Item 1A (Risk Factors)
- Revenue breakdown queries        → Segment reporting
"""

def llm_tree_search_with_expert(query, tree, expert_rules):
    # LLM uses these rules to guide its reasoning
    ...
```

## Chat API (Zero LLM Setup)

For quick Q&A without managing OpenAI calls:

```python
response = pi_client.chat_completions(
    messages=[{"role": "user", "content": "What are the key findings?"}],
    doc_id=doc_id
)
answer = response["choices"][0]["message"]["content"]
```

## Self-Hosted Option

Run the entire pipeline locally for full data privacy:

```bash
git clone https://github.com/VectifyAI/PageIndex.git
cd PageIndex
pip install -r requirements.txt

# Create .env with OpenAI key
echo "CHATGPT_API_KEY=your_key_here" > .env

# Run locally
python run_pageindex.py \
    --pdf_path ./document.pdf \
    --model gpt-4o-2024-11-20
```

## Project Structure

```
Vectorless_RAG/
├── README.md          # This file
├── VRAG.ipynb         # Interactive Jupyter notebook with examples
└── .git/              # Git repository
```

## Notebook Contents

The `VRAG.ipynb` notebook includes:

1. **Install & Setup** — Package installation and API key configuration
2. **Upload & Index** — Document processing and tree building
3. **Inspect Tree** — Visualize the document structure
4. **LLM Tree Search** — Core PageIndex retrieval mechanism
5. **End-to-End Pipeline** — Complete RAG workflow
6. **Expert-Guided Retrieval** — Domain-specific routing rules
7. **Chat API** — Zero-setup Q&A interface
8. **Self-Hosted Option** — Local deployment guide

## Use Cases

- **Annual Reports & 10-Ks** — Navigate complex financial documents
- **Research Papers** — Find specific methodologies or findings
- **Legal Documents** — Locate clauses, terms, and precedents
- **Textbooks & Manuals** — Access specific topics and sections
- **Technical Documentation** — Retrieve exact API references

## Advantages Over Vector RAG

| Aspect | Vector RAG | PageIndex |
|--------|-----------|-----------|
| **Relevance** | Similarity-based | Reasoning-based |
| **Structure** | Loses document hierarchy | Preserves natural boundaries |
| **Citation** | Arbitrary chunks | Exact sections + page numbers |
| **Domain Adaptation** | Requires fine-tuning | Prompt-based rules |
| **Cost** | Embedding storage + compute | LLM reasoning only |
| **Debugging** | Black box vectors | Inspectable tree structure |

## Requirements

- Python 3.8+
- OpenAI API key
- PageIndex API key (or self-hosted)

## Dependencies

- `pageindex` — PageIndex SDK
- `openai` — OpenAI client
- `python-dotenv` — Environment variable management

## License

This project uses the open-source PageIndex library available at [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex).

## Resources

- PageIndex Dashboard: https://dash.pageindex.ai
- Open Source Repo: https://github.com/VectifyAI/PageIndex
- API Documentation: https://docs.pageindex.ai
