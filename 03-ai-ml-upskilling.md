# AI/ML Upskilling Plan (Python → AI-Integrated Engineer)

You don't need to become an ML researcher. The premium is for engineers who can **productionize AI features reliably** — that's a backend/systems skill with an AI layer on top, which is exactly your Java+React+Python profile pointed in a new direction. AI-integrated engineers are commanding meaningfully higher pay right now, and this is genuinely one of the fastest ROI upgrades available to you.

## Phase 1 (Weeks 5-8): Foundations, in detail

**LLM API fundamentals**
- System prompts vs user prompts vs assistant messages — how conversation state/roles work
- Structured output: JSON mode / schema-constrained output, and why it matters for reliable downstream parsing
- Function/tool calling — how an LLM requests a tool invocation, and how your code executes it and returns results
- Streaming responses — why and when to stream (perceived latency) vs wait for full completion
- Temperature, top-p, and other sampling parameters — what they actually control
- Handling rate limits, timeouts, and retries gracefully (exponential backoff, fallback models)

**Embeddings & vector search**
- What an embedding is (a vector representation of meaning) and how cosine similarity/dot product measures closeness
- Choosing an embedding model — dimensionality tradeoffs, domain-specific vs general-purpose embeddings
- Vector DB options: pgvector (Postgres-native, good if you want to avoid a new datastore), Pinecone/Weaviate/Qdrant (standalone, more built-in ANN features)
- Approximate Nearest Neighbor (ANN) search conceptually — why exact search doesn't scale, what HNSW/IVF indexes trade off

**Cost & latency literacy**
- Token counting — how input/output tokens map to cost, and how prompt length affects both cost and latency
- Caching strategies for LLM calls — exact-match caching, semantic caching (cache near-duplicate queries)
- This is what separates "can call an API" from "can ship this in production" — interviewers notice this distinction

## Phase 2 (Weeks 9-10): Build a RAG pipeline, in detail

RAG (Retrieval-Augmented Generation) is the single most commonly asked practical AI system in interviews and real product work right now.

**Pipeline stages to implement and understand deeply**
- **Ingestion**: parsing documents (PDF/HTML/markdown), cleaning text, metadata extraction
- **Chunking strategy**: fixed-size chunking vs semantic/structure-aware chunking, chunk overlap tradeoffs, and how chunk size affects retrieval quality
- **Embedding**: batch embedding generation, handling embedding model updates/versioning
- **Vector store**: indexing, metadata filtering (e.g., filter by document source or date alongside vector similarity)
- **Retrieval**: top-k retrieval, similarity thresholds, hybrid search (combining keyword/BM25 search with vector search — often outperforms pure vector search)
- **Reranking (optional but valuable to know)**: using a cross-encoder or reranking model to reorder initial retrieval results for better precision
- **Generation**: constructing the final prompt with retrieved context, handling context window limits, citing sources in the response

**What to be able to discuss**
- Chunk size tradeoffs (too small loses context, too large dilutes relevance and wastes tokens)
- Retrieval quality metrics (precision/recall of retrieved chunks, relevance to the query)
- Hallucination mitigation — grounding responses strictly in retrieved context, instructing the model to say "I don't know" when context is insufficient
- When RAG isn't the right tool — vs. fine-tuning (when you need the model to learn a style/format, not just facts) vs. simple keyword search (when semantic understanding isn't needed)

- Use a small, real dataset (your own project docs, a public FAQ set, or open documentation) so you have a genuine demo, not a toy.

## Phase 3 (Weeks 11-14, overlaps with flagship project): Agents & orchestration, in detail

**Core agent concepts**
- Tool/function calling as the mechanism by which an agent takes actions beyond text generation
- Multi-step planning — how an agent breaks a goal into steps and decides what to do next (ReAct-style reasoning-then-acting loops)
- Memory — short-term (conversation context) vs long-term (persisted state/facts across sessions)
- Orchestration patterns — single-agent with tools vs multi-agent systems where specialized agents hand off tasks

**Framework exposure (know concepts framework-agnostically, one framework hands-on)**
- LangChain or LlamaIndex for structured pipelines, or a lighter-weight direct-API approach to fully understand what the frameworks abstract away
- Understand what a framework buys you (faster prototyping, standard patterns) vs. its cost (abstraction overhead, debugging difficulty) — interviewers value engineers who understand the tradeoff, not just framework users

**Build something real**
- Automate a workflow you actually do at work (a PR summarizer, a log-analysis assistant, a support ticket triager)
- This becomes the AI feature inside your flagship project (Java microservices backend + React frontend + this AI feature, as one integrated system) — see the master roadmap's Stage 3.

## Phase 4 (Weeks 13-16): Production concerns, in detail (this is what makes you hireable, not just "aware of AI")

**Evaluation**
- Golden datasets — a curated set of query/expected-answer pairs to test against as you change the pipeline
- Human evaluation loops — spot-checking outputs, especially before/after changes
- Simple automated checks — response format validation, relevance scoring against retrieved context

**Guardrails**
- Input validation — sanitizing and bounding user input before it reaches the model
- Output filtering — checking generated content before returning it (especially for sensitive domains)
- Handling adversarial prompts / prompt injection attempts at a conceptual level

**Observability**
- Logging prompts and responses (with care around sensitive data) for debugging and quality monitoring
- Tracing multi-step agent calls — understanding which tool call or reasoning step caused an unexpected outcome
- Cost monitoring — tracking token spend per feature/user to catch runaway costs early

**Security basics**
- Prompt injection awareness — untrusted content (e.g., retrieved documents, user uploads) can contain instructions that try to hijack the model's behavior
- Never exposing sensitive/internal data to LLM calls without deliberate design (what data crosses the trust boundary, and why)

## What to be able to say in an interview by the end of this track

- "I designed and shipped a RAG-based feature — here's how I chose chunk size, here's how I evaluated retrieval quality, here's what broke in production and how I fixed it."
- "I can discuss when to use RAG vs. fine-tuning vs. a simple rules engine, and the cost/latency tradeoffs of each."
- "I understand how to keep an LLM-integrated feature reliable and observable, not just how to call an API."

That's a genuinely differentiated story most 7-YOE Java/React engineers can't tell — it's worth the investment.

## Resources
- Anthropic's and OpenAI's own API documentation and prompting guides — primary sources, keep them updated in your notes since this space moves fast
- DeepLearning.AI short courses (LangChain, RAG-specific ones) — good for structured intros, 1-2 hours each
- Real engineering blogs from companies shipping AI features in production (search for recent posts, this space changes month to month)

## Time-boxing note
Don't let this track balloon past its allotted weeks in the master roadmap — the goal is credible, demonstrable competence with one real project, not mastery. System design and DSA remain your primary interview gatekeepers; AI/ML is your differentiator on top of a solid base, not a replacement for it.
