# 🚀 Advanced RAG (Retrieval-Augmented Generation) Notes

## 1. What is RAG?

* RAG retrieves relevant external data
* Inject this external information with LLM
* Help LLM generate more apt response using the injected knowledge.

## 2. Backstory

* Basically LLMs are data science models.
* They are trained on very large publically available language data.
* So they just predict the next token/word and that is it.
* Training LLM is not simple - costly afair.
* So idea is - if we can't train the model inject he necessary external info in the context to generate more relevant responses.

## 3. RAG - Reward & Risk?


| Benefits | Risks |
| :--- | :--- |
| Better answer quality | Garbage in, garbage out |
| Proprietary content to answer questions | Bad chunking strategy could impact the quality of results |
| Less hallucination | Sensitive data leak (PII, PCI data may feed into LLM context) |
| Source citations | Role-Based Access Control (if not implemented properly, may lead to unauthorized information leaks) |
| No knowledge cutoff | Older / smaller LLM choice impacts final answer quality (low faithfulness) |

## 4. Build vs. Buy Analysis for RAG

| Dimension | Build (Open-Source / Custom Stack) | Buy (Managed RAG / SaaS Platforms) |
| :--- | :--- | :--- |
| **Data Privacy** | 100% control, <br/>zero third-party data exposure. | Data passes through vendor infrastructure (check PCI/SOC2/HIPAA). |
| **Customization** | Full control over chunking, custom rerankers, and hybrid weights. | Locked into vendor's default parsing and retrieval algorithms. |
| **Time-to-Market** | Slow. Weeks/months | Fast. Days/hours via turnkey APIs and out-of-the-box connectors. |
| **Cost** | High engineering cost upfront. <br/> to develop, tune, deploy. <br/> Low maintainance/running cost. | Moderate.<br /> Per seat/usage licensing cost.
| **Maintenance** | 100% control on data change management, Role based access control. Infra mgmt is your responsibility.| Mostlly serverless, Zero infra maintenance; Vendor manage auto scaling and infra upgrades |
| **Examples** | Custom built Simple RAG / Agentic RAG / etc. | Vertex AI Discovery Search APIs, Vertex AI Rag Engine. |

## 5. Define Knowledge Cutoff:
* LLM is trained only once. Last date till which info is used for training LLM is called knowledge cutoff.
* LLM lack any information post this date.
* This is a blind spot for LLM.
* RAG solves this problem by pullling latest upto dte info to enrich context before responding.


## 6. Comparison: Transfer Learning vs. Fine-Tuning vs. RAG

| Feature | Transfer Learning | Fine-Tuning | RAG (Retrieval-Augmented Generation) |
| :--- | :--- | :--- | :--- |
| **Core Concept** | Reusing a pre-trained general model and enhancing it with domain-specific data instead of training from scratch. | Adjusting an existing LLM's internal parameters (weights) for specific tasks. | Feeding external data into the model at runtime without retraining it. |
| **Model Weights** | Modified / Retrained | Adjusted (via techniques like **PEFT** & **LoRA**) | **Unchanged** (No model training) |
| **Complexity & Cost** | Moderate | High (Costly and complicated) | Lower (Simpler than fine-tuning) |
| **Examples / Tools** | Adding Payment domain terms (e.g., *Auth flow = high risk*) to **VADER** or **spaCy**. | Using **PEFT** or **LoRA** on an LLM. | Grounding an LLM with external documents on the fly. |

---

## 7. Major Steps in RAG Workflow?

Overview of RAG process, combining external documents and user input into an LLM prompt to get tailored output.

![alt text](RAG_Steps_simple.png)

## 8. RAG pipeline steps

![alt text](RAG_steps.png)

---

## 9. Typical Components in a RAG Pipeline
* **Document Loader / Parser:** 
  - Extracts clean text/tables from messy PDFs, HTML, and Docs.
  - In case of multimodal RAG convert audio to text / Image to text caption / video to transscript text as part of loadin gprocess.

* **Chunker:** 
  - Splits parsed text into smaller, context-preserving segments.
  - Smaller chunks => better retrieval quality.
  - Most important step - No one fit for all - Multiple strategies to be experimented and finalized.

* **Embedder:** 
  - Neural network model that turns text into dense numerical vectors.
  - These models are actul brain of the LLM.
  - e.g. - text-embedding-3-small from open AI, gimini-embedding-2 from google etc.

* **Vector Database:** 
  - Specialized storage engine built for ultra-fast similarity search.
  - Unlike traditional databses it doesn't match words/rows/ columns. but try and match the meaning.
  - Vector => magnitude and direction. so uses things like cosine similarity.
  - cos(0) = 1 i.e. - exact match. cos(90) = 0 i.e. perpendicular/orthogonal/irrelevant. cos(180) = -1 i.e. - dimentrically opposite, etc.
  - Algorithms such as **HNSW (Hierarchical Navigable Small World)**, IVF, PQ (Product Quantization), and LSH (Locality Sensitive Hashing) **organize vectors for fast** Approximate Nearest Neighbor **(ANN) searches**.

* **Retriever:** 
  - Fetches candidate chunks using keyword, vector, or hybrid search.
  - **Keyword search** | sparse search | Best Match 25 (`BM25`) | Based of TF/IDF
  - **Semantic search** | dence search | Approx nearest neightbor search | meaning based search
  - **Hybrid search** | combines both | best of both

* **Reranker:** 
  - Precision filter that re-orders retrieved results by true relevance before LLM ingestion.
  - Move more relevant chunks above / first so that LLM can generate better response.

* **Generator (LLM):** 
  - Reasoning engine that synthesizes the final human-readable response.
  - using query and retrieved chunks generates final response.

## 10. Vector DB Comparison: ChromaDB vs. pgvector vs. FAISS

| Dimension | ChromaDB | pgvector (PostgreSQL) | FAISS (Meta) |
| :--- | :--- | :--- | :--- |
| **Core Architecture** | Open-source AI-native vector database. | Vector similarity extension for PostgreSQL. | Low-level C++/Python similarity search library (not a full DB). |
| **Usability & Setup** | **Easiest.** `pip install chromadb` and run in-memory or locally in 3 lines of Python. | **Moderate.** Requires setting up/managing a Postgres instance and enabling the extension. | **Steep.** Requires manual management of indexes, memory, and persistence. |
| **Experimentation** | **Best-in-class.** Built-in embedding functions, zero config, great for Jupyter notebooks. | **Good.** Easy if you already have Postgres running, otherwise overkill for quick tests. | **Great for ML benchmarks.** Ideal for testing index algorithms (IVF, HNSW) and GPU speed. |
| **Production Readiness** | **Moderate-High.** Good client-server mode and cloud offering, though newer for massive scale. | **Highest.** Inherits Postgres ACID compliance, backups, replication, and mature scaling. | **Low (Out-of-the-box).** Lacks built-in CRUD, metadata filtering, replication, or APIs. |
| **Metadata Filtering** | Built-in and intuitive (JSON-like `where` clauses). | **Best.** Full SQL power (joins, complex `WHERE` filters, relational data). | **None natively.** Must be built manually alongside external storage (e.g., SQLite/Redis). |

## 11. Retrievall Algo Comparison


| Feature | BM25 (Lexical) | Semantic Search (Vector) | Hybrid Search |
| :--- | :--- | :--- | :--- |
| **How it ranks** | Exact word matches, rarity (IDF), repetition saturation, and document length | Embedding closeness (vector similarity) capturing meaning and intent | Runs both in parallel and fuses results (e.g., Reciprocal Rank Fusion or weighted scores) |
| **Strengths** | Names, SKUs/IDs, error codes, acronyms, exact terms, fast/explainable indexing | Synonyms, paraphrases, natural-language questions, conceptual similarity | Handles mixed queries well; strong recall and precision across varied inputs |
| **Weaknesses** | Misses synonyms or rephrased concepts without shared words | Can miss exact codes/identifiers or pull conceptually close but off-target items | Higher system complexity and compute/storage cost (inverted + vector index + fusion) |
| **Best for** | Code, logs, product codes, legal/compliance lookups, exact identifiers | Conversational Q&A, thematic discovery, "more like this" recommendations | RAG pipelines, enterprise search, e-commerce, and unpredictable user queries |


## 12. Different Kinds of RAG

| RAG Type | Core Mechanism | Best Use Case | Latency / Cost |
| :--- | :--- | :--- | :--- |
| **Naive / Plain RAG** | Simple Retrieve $\rightarrow$ Stuff Prompt $\rightarrow$ Generate. | Basic FAQ bots, simple doc Q&A. | Low / Cheap |
| **Advanced RAG** | Adds query rewriting, hybrid search, and reranking. | Enterprise search, noisy/large datasets. | Medium / Moderate |
| **Multimodal RAG** | Indexes and retrieves cross-modal data (text, images, audio, video) using unified embeddings or VLMs. | PDFs with charts/tables, video archives, e-commerce catalogs. | Medium–High / Moderate–Expensive |
| **GraphRAG** | Combines Knowledge Graphs with vector search for multi-hop links. | Legal discovery, medical research, fraud rings. | High / Expensive |
| **Agentic RAG** | Autonomous AI agent plans, uses tools, loops, and self-corrects. | Complex multi-step research & workflow automation. Uses ReAct Agents. | Very High / Expensive |


## 13. Types of Chunking

![alt text](Chunking_Types.png)
* **Fixed-Length Chunking:** Cuts text strictly every $N$ characters/tokens regardless of sentence breaks.
* **Sliding Window (With Overlap):** Fixed cuts where each chunk repeats $X\%$ of the previous chunk to preserve boundary context.
* **Without Overlap:** Hard cuts back-to-back; saves storage but risks splitting key facts in half.
* **Recursive Character Splitting:** Tries splitting by paragraphs first, then sentences, then words until chunk fits size limit.
* **Semantic Chunking:** Uses embeddings to detect topic shifts and splits only when meaning changes.
* **AST Code Aware (Hierarchical) Chunking:** AST = Abstract Syntax Tree i.e. - parser aware of the programming language syntax. So chunk by function/module/class etc. Useful for coding/autocompletion usecases.
* **Document-Formatting Based:** Splits using structural markers like Markdown headers (`#`), HTML tags, tables or page breaks.

---

## 14. Important RAGAS Metrics - Without Ground Truth

- No ground truth needed, so evaluation can be automated.
- So they are typical metrix to monitor in prod for performance degradation etc.

| - | **Query** | **Context** | **Response** |
| :--- | :--- | :--- | :--- |
| **Query** | - | **Context Relevance (Precision)** <br/> Measures how much of the retrieved context is relevant (actually useful). <br/> `No ground truth needed.` LLM compare final answer and chunk to decide how useful chunk was. <br/>**e.g.** -<br/> Query = "What is the standard battery life of the iPhone 15 Pro?" <br/> Context=["23 hours video playback, "20 hours video streaming", "75 hours audio playback", "3000 mAH",, "Lithium-ion batteries"] <br/> 3/5 useful context so 60% context relevance/Preceion.| - |
| **Context** | - | - | **Faithfulness (Grounding)** <br/> Measures whether every claim in the generated answer is supported by the retrieved context.<br/> `No ground truth needed.` <br/>**e.g.** -<br/> Context= ["Refunds are allowed within 30 days of delivery.", "Refund is shipped for free."] <br/> Response = "You can refund within 30 days with free shipping." <br/>Response has 2 claims,both are supported by the context, so faithfulness is 1 |
| **Response** | **Answer Relevance** <br/> Measure how directly the generated answer addresses the user's question.<br/> `No ground truth needed.` Judge LLM generate question from generated answer and measure its semantic similarity with query. `Answer may not be factuallly correct`<br/>**e.g.** - <br/>Query = "What is the return window?" <br/>Response ="30 days from date of delivery" | - | - |

![RAG Triad Diagram](https://www.trulens.org/assets/images/RAG_Triad.png)

## 15. Important RAGAS Metrics - With Ground Truth

These measures need ground truth (answers), so they are typically used for automation testing / production smoke testing.

#### `Context Recall`
- Measures how much of the expected chunks are present in the retrieved context.
- Expected chunks => Known answers which should be retrieved for final answer generation.
- Low context recall => Bad retrieval Inturn bad chunking / bad/smaller embedding vector space.

#### `Answer Correctness`
- Check if final answer is factually correct or not.
- `Answer relevance` doesn't check the fact. But this metrics does check if answer is correct or not.

#### ` Answer Semantic Similarity`
- Embed the expected answer (ground truth) and compare it with embeddings of the generated answer.
- Expected to have high similarity. Higher the better.

## 16. RAGAS Metrics - 1 pager

![alt text](RAGAS_Metrics.png)

*Image Credit & Source: [TruLens Documentation - The RAG Triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/)*


## 17. How do I monitor RAG performance? How do I detect and resolve issues with my RAG system?

### Decision Triggers (When to Act)
* **Golden Dataset Regression:** CI/CD evaluation drops below baseline thresholds (e.g., Faithfulness < 0.90, Context Precision < 0.80).
* **Production Drift & SLOs:** P95 latency breaches SLA, fallback ("I don't know") rate spikes, or negative user feedback trends upward.
* **Data/Model Changes:** Major corpus ingestion, schema updates, or LLM/embedding version upgrades.

### Production & Operational Metrics
* **A. High Fallback / Unanswered Rate**
  * **Signal:** Spike in "No answer" responses -> Knowledge gap in corpus.
  * **Action:** Topic clustering on failed queries -> Ingest missing docs -> Improve metadata tagging.
* **B. Negative User Feedback (Thumbs Down / Low CSAT)**
  * **Signal:** Incomplete, outdated, or poor-quality answers.
  * **Action:** Analyse type of failure (Retrieval vs. Generation) fine-tuning.
* **C. High Latency (Slowness)**
  * **Signal:** P95/P99 response time exceeds SLA.
  * **Action:** Enable **Semantic Caching** -> Stream tokens -> Set thinking budget to 0 / use smaller router models -> Cap ReAct agent loops (e.g., max 3 iterations) -> Horizontal scaling.

### Retrieval Evaluation & Fixes
* **A. Context Precision (Relevance)** *(Reference-Free / LLM-as-a-Judge)*
  * **Metric:** Ratio of retrieved chunks relevant to the **user query** (Judge LLM scores chunk-to-query relevance).
  * **Low Score Means:** High noise, poor retrieval, bad chunking.
  * **Action:** Add **Cross-Encoder Reranker** -> Tune `top_k` -> Optimize chunk size/overlap -> Upgrade embedding model.


### Generation Evaluation & Fixes
* **A. Faithfulness (Groundedness)** *(Reference-Free / LLM-as-a-Judge)*
  * **Metric:** % of claims in the generated answer strictly supported by retrieved chunks.
  * **Low Score Means:** Hallucination, ignoring context, parametric knowledge leakage.
  * **Action:** Harden system prompt (strict grounding + citation requirement) -> Lower `temperature` (0.0–0.2) -> Upgrade generator LLM -> Add NLI/guardrail checks.
* **B. Answer Relevance** *(Reference-Free / LLM-as-a-Judge)*
  * **Metric:** Judge LLM generates synthetic queries from the answer and compares similarity to the original user query. *(Note: High relevance does not guarantee factual accuracy).*
  * **Low Score Means:** Off-topic, verbose, or incomplete responses.
  * **Action:** Refine system prompt formatting/persona -> Implement query intent classification -> Upgrade generator LLM.


#### Step-by-Step Troubleshooting Workflow
1. Audit Retrieval Independently First
2. Fix Ingestion & Retrieval Before Touching Prompts
3. Constrain and Verify Generator Output

## 18. RBAC with RAG using metadata, and citations.

Enforce Role-Based Access Control (RBAC) in RAG by - 
1. **Stamping** every document chunk with **permission metadata at ingestion** and
2. applying **pre-filtering inside the vector search** index using the caller's verified roles. 
3. Never ask LLM to "ignore restricted docs." 
4. Pair that with **chunk-level citations** so users only see and click sources they are authorized to read.
5. As additional safety, use **guardrails to verify citation access**.

#### `E.g. - RBAC metadata at the time of ingestion`
Attach access attributes to every chunk before embedding and indexing so retrieval filters can evaluate permissions deterministically:

```json
{
  "chunk_id": "chk_9042",
  "text": "Quarterly chargeback dispute window closes in 30 calendar days...",
  "metadata": {
    "allowed_roles": ["disputes_ops", "compliance_auditor"],
    "department": "card_operations",
    "classification": "confidential",
    "doc_id": "POL-CB-2026-04",
    "title": "Chargeback Handling SOP v4",
    "page_number": 12,
    "source_url": "[https://intranet.example.com/docs/POL-CB-2026-04#page=12](https://intranet.example.com/docs/POL-CB-2026-04#page=12)"
  }
}
```

## 19. Common Industry Use Cases
* **Customer Support:** Instant troubleshooting bots grounded in product manuals and past support tickets.
* **Legal & Compliance:** Contract review, clause comparison, and regulatory policy Q&A with exact citations.
* **Healthcare & Pharma:** Clinical trial search and medical guideline assistants for doctors.
* **FinTech & Banking:** Analyzing quarterly earnings reports (10-K filings) and internal risk policies.
* **Enterprise Internal Search:** Unified company brain querying Confluence, Slack, Notion, and Google Drive simultaneously.
* **Software Engineering:** Codebase Q&A assistants grounded in internal Git repositories and API documentation.

## 20. More on Multimodal RAG

It is completely possible to build  RAG on top of audio/video data. This is called **Multimodal RAG** (or **Visual / Video RAG**), where the system retrieves images, video clips, and audio transcripts alongside text to answer your query.

#### 3 Ways Multimodal RAG Works
* **Text-Grounded (Captioning):** Converts images/videos into text first using ASR, OCR, and Vision-Language Models (VLMs) to describe scenes, then runs standard text RAG. Great for lectures, tutorials, and slide decks; cheaper to run, though it can miss silent visual details.
* **Shared Vector Space:** Uses multimodal embeddings (like CLIP or SigLIP) to map images, video frames, and text into the **same vector space** so a text query directly matches visual content. Useful for silent footage, product catalogs, and visual search, at higher ingestion cost.
* **Hybrid (Text Search + Visual Generation):** Retrieves relevant items via text transcripts/captions or visual search, then passes the **actual raw images or video frames** directly into a multimodal LLM to generate the answer. Strong for charts, diagrams, and visual manuals.

#### How Video RAG Handles Long Recordings
* **Frame Downsampling:** Extracts key frames (for example, 1 frame per second or on scene changes) instead of indexing every frame.
* **Timestamp Metadata:** Stores `start_time` and `end_time` metadata per segment so answers can link directly to the exact moment in the video.


---

## 🎥 Short Video References (Quick Visual Learning)
* **IBM Technology — What is Retrieval-Augmented Generation (RAG)?** (~6 mins): [Watch on YouTube](https://www.youtube.com/watch?v=T-D1OfcDW1M)
* **IBM Technology — What is Agentic RAG?** (~7 mins): [Watch on YouTube](https://www.youtube.com/watch?v=qN_2fnrRzjs)