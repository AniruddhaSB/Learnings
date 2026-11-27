# 🚀 Advanced RAG (Retrieval-Augmented Generation) Notes

---

## 1. What is RAG?

Retrieval-augmented generation (RAG) is an artificial intelligence (AI) technique that **combines information retrieval with large language model (LLM)** generation. Rather than relying only on pre-trained model parameters, **RAG acquires relevant external data** from a knowledge base, vector database, or enterprise repository, and **injects it into the model’s context window before generating a response.** 

Retrieval-Augmented Generation (RAG) is an AI framework that **connects a large language model (LLM) to external, up-to-date data sources before it answers a prompt.**


---

## 2. Why Use RAG? (Benefits)
* **Zero Hallucination:** Grounds answers in actual retrieved facts.
* **Live Data Access:** Answers questions on today's news/data without retraining.
* **Private Data Security:** Keeps proprietary docs out of public LLM training sets.
* **Cost-Effective:** Way cheaper than fine-tuning a model every week.
* **Source Citations:** Proves *where* the answer came from (trust & auditability).

---

## 3. How Does It Work?

### Visual Pipeline
![RAG Architecture Diagram](https://docs.aws.amazon.com/images/sagemaker/latest/dg/images/jumpstart/jumpstart-fm-rag.jpg)
*Image Credit & Source: [AWS SageMaker Documentation - RAG Architecture](https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-customize-rag.html)*

### RAG System Process Overview
Overview of RAG process, combining external documents and user input into an LLM prompt to get tailored output.

![alt text](RAG_Wikipedia.png)

### Step-by-Step Flow

1. **Chunking:** Chopping large documents into bite-sized pieces.
2. **Embedding:** Converting text chunks into number lists (vectors) capturing meaning.
3. **Retrieval / Search:** Finding top-K chunks mathematically closest to the user's question.
4. **Rerank:** Using a smarter cross-encoder model to re-score and push the *best* chunks to the top.
5. **Context Building:** Stuffing the user prompt + top chunks into a single prompt template.
6. **Generation:** LLM reads the stuffed prompt and writes a coherent answer.
7. **Citation:** Attaching document links/page numbers back to specific claims in the answer.

![alt text](RAG_steps.png)

---

## 4. Typical Components in a RAG Pipeline
* **Document Loader / Parser:** Extracts clean text/tables from messy PDFs, HTML, and Docs.
* **Chunker:** Splits parsed text into smaller, context-preserving segments.
* **Embedder:** Neural network model that turns text into dense numerical vectors.
* **Vector Database:** Specialized storage engine built for ultra-fast similarity search.
* **Retriever:** Fetches candidate chunks using keyword, vector, or hybrid search.
* **Reranker:** Precision filter that re-orders retrieved results by true relevance before LLM ingestion.
* **Orchestrator:** Glue framework (e.g., LangChain, LlamaIndex) managing prompt flow and logic.
* **Generator (LLM):** Reasoning engine that synthesizes the final human-readable response.

---

## 5. Different Kinds of RAG

![Agentic RAG Workflow](https://weaviate.io/assets/images/agentic-rag-6060246094931227260454201c90822b.png)
*Image Credit & Source: [Weaviate Blog - What is Agentic RAG?](https://weaviate.io/blog/what-is-agentic-rag)*

| RAG Type | Core Mechanism | Best Use Case | Latency / Cost |
| :--- | :--- | :--- | :--- |
| **Naive / Plain RAG** | Simple Retrieve $\rightarrow$ Stuff Prompt $\rightarrow$ Generate. | Basic FAQ bots, simple doc Q&A. | Low / Cheap |
| **Advanced RAG** | Adds query rewriting, hybrid search, and reranking. | Enterprise search, noisy/large datasets. | Medium / Moderate |
| **Modular RAG** | Plug-and-play blocks (routing, memory, search modules). | Custom multi-source enterprise pipelines. | Medium / Moderate |
| **GraphRAG** | Combines Knowledge Graphs with vector search for multi-hop links. | Legal discovery, medical research, fraud rings. | High / Expensive |
| **Corrective RAG (CRAG)** | Grades retrieved docs; triggers web search if local docs fail. | High-accuracy domains needing fallback data. | High / Moderate-High |
| **Agentic RAG** | Autonomous AI agent plans, uses tools, loops, and self-corrects. | Complex multi-step research & workflow automation. | Very High / Expensive |

---

## 6. Types of Chunking
* **Fixed-Length Chunking:** Cuts text strictly every $N$ characters/tokens regardless of sentence breaks.
* **Sliding Window (With Overlap):** Fixed cuts where each chunk repeats $X\%$ of the previous chunk to preserve boundary context.
* **Without Overlap:** Hard cuts back-to-back; saves storage but risks splitting key facts in half.
* **Document-Formatting Based:** Splits using structural markers like Markdown headers (`#`), HTML tags, or page breaks.
* **Recursive Character Splitting:** Tries splitting by paragraphs first, then sentences, then words until chunk fits size limit.
* **Semantic Chunking:** Uses embeddings to detect topic shifts and splits only when meaning changes.
* **Parent-Child (Hierarchical) Chunking:** Searches small granular child chunks for accuracy, but feeds larger parent chunks to the LLM for context.

---

## 7. Risks & Limitations of RAG
* **Garbage In, Garbage Out:** Poor PDF parsing or bad chunking ruins answers regardless of LLM power.
* **Lost in the Middle:** LLMs often ignore relevant facts buried in the middle of very long context windows.
* **Retrieval Misses:** If the retriever fails to find the right chunk, the LLM cannot answer (or hallucinates).
* **Latency Overhead:** Embedding + Vector Search + Reranking adds noticeable delay compared to raw LLM calls.
* **Permission Leaks:** Failing to enforce user-level access controls (ACLs) can expose confidential docs to unauthorized users.
* **Multi-Hop Blindness:** Standard vector search struggles when an answer requires connecting facts across 5 different documents.

---

## 8. Build vs. Buy Analysis for RAG

| Dimension | Build (Open-Source / Custom Stack) | Buy (Managed RAG / SaaS Platforms) |
| :--- | :--- | :--- |
| **Data Privacy** | 100% VPC / On-prem control; zero third-party data exposure. | Data passes through vendor infrastructure (check SOC2/HIPAA). |
| **Customization** | Full control over chunking, custom rerankers, and hybrid weights. | Locked into vendor's default parsing and retrieval algorithms. |
| **Time-to-Market** | Weeks/months to build, tune, and deploy production infra. | Days/hours via turnkey APIs and out-of-the-box connectors. |
| **Maintenance** | High engineering overhead (scaling vector DBs, parser updates). | Zero infra maintenance; vendor handles upgrades and scaling. |
| **Cost Structure** | Lower unit cost at massive scale; high upfront engineering cost. | Predictable per-seat/usage pricing; gets expensive at high volume. |

---

## 9. How to Evaluate RAG Quality (RAG Triad & Core Metrics)

![RAG Triad Diagram](https://www.trulens.org/assets/images/RAG_Triad.png)
*Image Credit & Source: [TruLens Documentation - The RAG Triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/)*

* **Context Precision:** Are the retrieved chunks actually relevant, and ranked at the top?
  * *Example:* You ask *"How to reset Wi-Fi?"* Top chunk is *"Wi-Fi Reset Guide"* (High Precision) vs. *"Company History"* (Low Precision).
* **Context Recall:** Did the retriever find *all* the facts needed to answer the question?
  * *Example:* Answer requires both *Part A* and *Part B* from the manual, but retriever only fetched *Part A* (50% Recall).
* **Faithfulness (Groundedness):** Is the final answer strictly derived from retrieved chunks without making things up?
  * *Example:* Chunk says *"Refunds take 5 days."* LLM answers *"Refunds take 5 days and include a free voucher"* (Low Faithfulness — voucher was hallucinated).
* **Answer Relevance:** Does the final output directly answer what the user actually asked?
  * *Example:* User asks *"What is the price?"* LLM outputs *"The product is blue and made of steel"* (Low Relevance).

* **LLM-as-a-judge** is the default approach in RAGAS o evaluate RAGAS Faithfulness (as well as several other RAGAS metrics).

![alt text](RAGAS_Metrics.png)

---

### Question
How do I detect if my RAG is not performing well, how do I fix it?

### Answer
To diagnose a failing RAG pipeline, separate **retrieval failures** (the system fetched the wrong chunks) from **generation failures** (the LLM ignored or twisted the right chunks). Track metric drops on a curated test dataset alongside production telemetry, then apply targeted fixes to the weak stage.

![alt text](image.png)

#### 1. How to Detect Poor RAG Performance
Build a "golden dataset" of 50–100 real user questions paired with expected ground-truth answers and source document IDs, then monitor two layers:

* **Offline Evaluation Metrics (RAGAS / DeepEval):**
  * **Low Context Recall:** The retriever missed the document chunk containing the actual answer.
  * **Low Context Precision / Relevancy:** The right chunk was fetched, but ranked too low beneath irrelevant noise.
  * **Low Faithfulness:** The LLM hallucinated facts not present in the retrieved chunks.
  * **Low Answer Relevancy:** The LLM stayed grounded in the context, but dodged or misunderstood the user's actual question.
* **Production Signals (Live Telemetry):**
  * High rates of `"I don't know"` / fallback responses despite the answer existing in your knowledge base.
  * Users rephrasing the same question multiple times in one session (query reformulation loops).
  * Thumbs-down feedback, low citation click-through rates, or P95 latency spikes above your SLA.

#### 2. Diagnostic Triage & Fixes
Match your symptom to the failing pipeline stage and apply the least invasive fix first:

| Symptom / Metric Drop | Root Cause | Targeted Fix |
| :--- | :--- | :--- |
| **Low Context Recall** (Relevant docs never appear in top-$K$) | Chunk boundaries split key facts, exact keywords (SKUs/codes) are missed by dense embeddings, or phrasing mismatches. | Switch to **Hybrid Search** (BM25 + Dense vectors), add **overlap** or **semantic/parent-child chunking**, or enable **query rewriting / HyDE**. |
| **Low Context Precision** (Right chunk is fetched, but ranked too low) | Retrieving too many chunks ($K=20+$) floods the prompt with noisy, loosely related text. | Add a **Cross-Encoder Reranker** (e.g., Cohere Rerank, BGE-Reranker) to filter top-25 candidates down to top-3/5. |
| **Garbled Tables / Missing Chart Facts** | Naive PDF text extraction scrambles multi-column layouts, tables, and diagrams. | Upgrade document parsing to layout-aware parsers (Docling, Unstructured, LlamaParse) or **vision-based retrieval** (ColPali). |
| **Low Faithfulness** (Hallucinations despite good context) | Weak system prompt, high temperature, or "Lost in the Middle" distraction from bloated context. | Set `temperature=0`, tighten system instructions to strictly forbid external knowledge, and enforce **inline sentence citations**. |
| **Low Answer Relevancy** (Off-topic or incomplete synthesis) | Complex multi-part questions require reasoning across several documents or tool calls. | Upgrade from single-shot Naive RAG to **Query Decomposition** (sub-questions) or **Agentic RAG** loops. |

#### 3. Step-by-Step Troubleshooting Workflow
1. **Audit Retrieval Independently First:** Run failing test queries through the retriever alone and inspect the top-5 raw chunks before the LLM sees them; verify whether the ground-truth answer physically exists in those top-5 chunks.
2. **Fix Ingestion & Retrieval Before Touching Prompts:** If the answer is missing from top-5 chunks, inspect parsed text for broken tables or split sentences, then enable Hybrid Search and a Cross-Encoder Reranker until Context Recall and Precision improve.
3. **Constrain and Verify Generator Output:** Once top-5 chunks reliably contain the answer, enforce strict grounding prompts, set `temperature=0`, and require chunk-level citations until Faithfulness exceeds `0.90`.

---

### Question
How to apply Role based access control (RBAC) with RAG using metadata, and citations.

### Answer
Enforce **Role-Based Access Control (RBAC)** in RAG by stamping every document chunk with permission metadata at ingestion and applying **pre-filtering** inside the vector/search index using the caller's verified roles—never by asking the LLM to "ignore restricted docs." Pair that with **chunk-level citations** so users only see and click sources they are authorized to read.

#### 1. Ingestion: Stamp Metadata on Every Chunk
Attach access attributes to every chunk before embedding and indexing so retrieval filters can evaluate permissions deterministically:

* **Role / Group Tags:** `allowed_roles: ["finance_analyst", "risk_lead"]` or `allowed_groups: ["grp_treasury"]`
* **Tenant / Domain Scope:** `tenant_id`, `department`, `classification` (`public`, `internal`, `confidential`, `restricted`)
* **Citation Metadata:** `doc_id`, `title`, `source_url` or `drive_file_id`, `page_number` or `section`, `chunk_id`, `updated_at`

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

---

## 10. Common Industry Use Cases
* **Customer Support:** Instant troubleshooting bots grounded in product manuals and past support tickets.
* **Legal & Compliance:** Contract review, clause comparison, and regulatory policy Q&A with exact citations.
* **Healthcare & Pharma:** Clinical trial search and medical guideline assistants for doctors.
* **FinTech & Banking:** Analyzing quarterly earnings reports (10-K filings) and internal risk policies.
* **Enterprise Internal Search:** Unified company brain querying Confluence, Slack, Notion, and Google Drive simultaneously.
* **Software Engineering:** Codebase Q&A assistants grounded in internal Git repositories and API documentation.

---

### Question
Is it possible to build RAG on images / videos?

### Answer
Yes, it is completely possible. This is called **Multimodal RAG** (or **Visual / Video RAG**), where the system retrieves images, video clips, and audio transcripts alongside text to answer your query.

#### 3 Ways Multimodal RAG Works
* **Text-Grounded (Captioning):** Converts images/videos into text first using ASR, OCR, and Vision-Language Models (VLMs) to describe scenes, then runs standard text RAG. Great for lectures, tutorials, and slide decks; cheaper to run, though it can miss silent visual details.
* **Shared Vector Space:** Uses multimodal embeddings (like CLIP or SigLIP) to map images, video frames, and text into the **same vector space** so a text query directly matches visual content. Useful for silent footage, product catalogs, and visual search, at higher ingestion cost.
* **Hybrid (Text Search + Visual Generation):** Retrieves relevant items via text transcripts/captions or visual search, then passes the **actual raw images or video frames** directly into a multimodal LLM to generate the answer. Strong for charts, diagrams, and visual manuals.

#### How Video RAG Handles Long Recordings
* **Frame Downsampling:** Extracts key frames (for example, 1 frame per second or on scene changes) instead of indexing every frame.
* **Timestamp Metadata:** Stores `start_time` and `end_time` metadata per segment so answers can link directly to the exact moment in the video.

---

### Question
Explain BM25 in short

### Answer
**BM25** (**Best Matching 25**) is a classic keyword-ranking algorithm that scores documents by how well they match exact query words. It rewards frequent matches and rare terms while preventing long documents or keyword stuffing from dominating results.

#### How BM25 Scores a Document
* **Term Frequency with Saturation:** More mentions of a search word raise the score, but gains flatten out so repeating a word 50 times does not overpower a 5-time match.
* **Inverse Document Frequency:** Rare terms (like an error code or product ID) boost scores far more than common words (like `"the"` or `"system"`).
* **Document Length Normalization:** Short, focused passages score higher than massive documents that only mention the word by chance.

#### Why It Matters in RAG
* **Exact Matches First:** Catches SKUs, error codes, acronyms, and exact names that semantic vector embeddings sometimes blur or miss.
* **Hybrid Search Partner:** Commonly paired with vector search (via Reciprocal Rank Fusion) so RAG gets both exact keyword hits and meaning-based matches.

---
### BM25 Vs Vector Search Vs Hybrid Search

| Dimension | BM25 (Sparse / Lexical) | Dense / Vector Search (Semantic) | Hybrid Search (BM25 + Dense) |
| :--- | :--- | :--- | :--- |
| **Core Mechanism** | Counts exact keyword matches using an inverted index (TF-IDF + document length normalization). | Converts text into numerical embeddings and finds nearest neighbors (e.g., cosine similarity / HNSW). | Runs BM25 and Dense Search in parallel, then merges ranked lists via Reciprocal Rank Fusion (RRF) or weighted scores. |
| **Primary Strength** | Exact strings: SKUs, error codes, proper nouns, legal citations, and rare out-of-vocabulary terms. | Conceptual intent: synonyms, paraphrases, vague natural-language questions, and cross-lingual queries. | High recall across mixed queries—catches both literal identifiers and semantic meaning. |
| **Biggest Blind Spot** | Fails on synonyms or rephrasing (e.g., `"cancel membership"` misses `"terminate subscription"`). | Blurs or misses exact character strings, part numbers, and unseen domain acronyms. | Higher system complexity and compute overhead from maintaining two indexes. |
| **Compute & Cost** | Very low; runs fast on CPU with zero neural model inference at query time. | Moderate to high; requires embedding model inference and high-RAM vector indexes. | Highest; requires both lexical and vector storage/query execution (often followed by a cross-encoder reranker). |
| **Best Use Case** | Log search, code/SKU lookup, compliance/regulatory clause matching. | Conversational Q&A, knowledge discovery, multilingual support. | Production enterprise RAG where users ask both natural-language questions and specific code/term lookups. |

---

## 🎥 Short Video References (Quick Visual Learning)
* **IBM Technology — What is Retrieval-Augmented Generation (RAG)?** (~6 mins): [Watch on YouTube](https://www.youtube.com/watch?v=T-D1OfcDW1M)
* **IBM Technology — What is Agentic RAG?** (~7 mins): [Watch on YouTube](https://www.youtube.com/watch?v=qN_2fnrRzjs)