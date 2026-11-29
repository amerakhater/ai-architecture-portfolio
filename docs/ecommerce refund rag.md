# E-Commerce Policy & Refund Assistant — RAG Architecture Notes

**Scope:** a customer-facing assistant (website chat widget and WhatsApp) that answers Arabic and English questions about returns, warranty and shipping. It draws on help-center pages, a CMS/knowledge base, internal PDF/DOCX manuals and scanned documents. It is documents-only and has no tools. Compliance follows Egypt's Personal Data Protection Law (Law 151/2020).
**Diagram:** [`diagrams/ecommerce-refund-rag.drawio`](../diagrams/ecommerce-refund-rag.drawio). Path A is ingestion and Path B is inference.

## 1. Architectural trade-off decisions

**A. Parsing, chunking & sync**
- *Fixed-window vs. structure-aware chunking.* Fixed 512-token windows are cheap but can split a rule from its condition (for example, "14 days" from "unopened items only"), which leads to wrong refund answers. **Choice: structure-aware chunking** (heading → section → numbered clause, 300–500 tokens, ~15% overlap, plus a breadcrumb prefix). Fixed-window is kept only as a fallback for flat OCR text. Accuracy matters more here than a small amount of extra parsing cost.
- *Update/delete tracking.* Each chunk ID is `doc_id:version:seq`, and a Document Registry stores each document's content hash and status. A new version is upserted first, then old-version chunks are deleted by `doc_id` filter. Documents removed at the source are deleted the same way. Retrieval also filters on `status=active` and `effective_from/to`, so a superseded policy is never quoted.
- *Sync cadence.* Changes trigger re-ingestion through webhooks and upload events (within minutes), and a **nightly reconcile** compares hashes to catch missed events and deletions. This is cheaper than hourly full re-crawls and fresher than a nightly-only schedule.
- *Hard formats.* Scanned Arabic documents go through Tesseract (ara+eng) with a per-page confidence score. Pages below 0.80 go to a human-review queue and are not indexed. Arabic text is normalized (alef forms, ى/ي, tatweel, diacritics), and the same normalization runs at query time.

**B. Embedding compute & retrieval**
- *Single CPU vs. multi-worker CPU vs. GPU.* The corpus is a few thousand policy documents with small daily changes. A single CPU is too slow for a full re-index, and a GPU would sit idle most of the time. **Choice: a queue with N CPU workers**, batched 32–64 chunks per call and scaled by adding workers. A temporary GPU is rented only for a full re-embed after a model change.
- *Embedding-model consistency.* One self-hosted multilingual model is pinned as `name@version`, and the collection is named after it (`policies__{model}@{version}`). The query path checks that the versions match and fails closed if they don't. A model upgrade builds a new collection and then switches the alias, so old and new vectors are never mixed.
- *Top-K tuning.* Hybrid dense + sparse search (important for Arabic keywords and SKU/policy terms) returns Top-K = 20, and a cross-encoder reranker keeps the top 5. If no chunk passes the relevance threshold, the assistant replies "I don't know". K and the threshold are tuned on a labelled set of real customer questions.

**C. Cost control & AI harness**
- *Short-circuiting.* A rules + small-classifier **intent gate** answers greetings and off-topic messages with templates, and routes refund actions and complaints to human handoff. None of these reach the Vector DB or the LLM, which cuts LLM calls and latency for a large share of chat traffic.
- *Prompt-only rules vs. bidirectional safeguard.* System-prompt rules alone can be bypassed by injection, and they cannot stop personal data being sent to the managed LLM. **Choice: an input and output safeguard around the LLM.** On input it detects injection and masks PII (phone, email, 14-digit national ID, card and order numbers) before any external call, as required by the Egyptian PDPL cross-border rules. On output it checks grounding and citations, scans for PII and internal-only text, and blocks refund commitments. Retrieval also enforces `visibility=customer`, so internal SOPs can never reach a customer.

## 2. Feasibility & over-engineering check

- **MVP scope:** the MVP starts as a **modular monolith**: one deployable unit with clear modules (ingestion, RAG service, safeguards), plus MinIO and Qdrant. **Extract first: the ingestion/embedding workers.** Their workload is bursty, CPU-heavy batch work that would otherwise compete with the latency-sensitive chat path, and they need to scale on their own during re-indexing.
- **Pushback:** a stakeholder may ask that the bot "approve and issue refunds itself". That is unrealistic and high-risk: LLM output is probabilistic, refunds move money, and eligibility depends on order data the bot doesn't have. **Alternative:** the bot explains the eligibility rules with citations, collects the case details and hands off to a human agent or the existing refund rules engine. It never states that a refund is approved.

## 3. Bonus — Admin guardrail config

```yaml
tone: "Polite, concise, brand voice; reply in the user's language (Arabic/English); no emojis on WhatsApp"
grounding: "Answer ONLY from retrieved policy chunks and cite [doc › section]. If no chunk passes the threshold, say: 'I couldn't find this in our policy' + help-center link + agent option"
forbidden_topics: ["refund/compensation approval or promises", "legal advice", "competitor comparison", "internal-only SOP content", "personal data of any customer"]
pii: "Mask phone, email, national ID, card and order numbers before any LLM call; never echo them back"
tool_access: "No tools in MVP — read-only policy retrieval; any action request (refund, cancel, address change) → human handoff"
```
