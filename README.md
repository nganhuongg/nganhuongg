<div align="center">

# Hi, I'm Huong 👋

**CS and Math undergraduate at Minerva University · Class of 2029**

Algorithms · Systems · Machine Learning

[LinkedIn](https://www.linkedin.com/in/nganhuongnguyenn) · [Email](mailto:nganhuong.nguyenn@gmail.com) · [Portfolio](https://nganhuongg.github.io/portfolio/)

</div>

---

I like understanding how things work beneath the interface: how an algorithm handles constraints, how model weights become executable computations, and how data moves through a working system. I am open to exploring new fields and contributing to real-world software systems.

## Tech Stack

**Languages**

[![Languages: C++, Python, TypeScript, MATLAB](https://skillicons.dev/icons?i=cpp,python,ts,matlab)](https://skillicons.dev)

C++ · Python · TypeScript · MATLAB

**Machine Learning & Data**

[![Machine learning and data: PyTorch, PostgreSQL](https://skillicons.dev/icons?i=pytorch,postgres)](https://skillicons.dev)

PyTorch · PostgreSQL

Also used: Hugging Face Transformers, NumPy, Pandas, Scikit-learn, SQL.

### Backend

[![Backend](https://skillicons.dev/icons?i=fastapi,flask,supabase)](https://skillicons.dev)

FastAPI · Flask · Supabase

### Frontend

[![Frontend](https://skillicons.dev/icons?i=react,nextjs,vite,tailwind)](https://skillicons.dev)

React · Next.js · Vite · Tailwind CSS

## Experience

### Software & AI Engineering Intern — The Salt Collections

**React · FastAPI · PostgreSQL · Supabase · Information Retrieval**

[View case study](https://nganhuongg.github.io/portfolio/projects/salt-collections.html)

Built a customer-support system for a hospitality business managing 41 properties. Staff previously had to search across spreadsheets, property-management systems, and internal documents to answer guest questions.

- Designed PostgreSQL schemas and synchronization pipelines to organize property information, operational procedures, and 5,000+ historical guest messages.
- Built a React management dashboard and FastAPI publishing service so staff could update property information and onboard new properties without changing the agent's logic.
- Built an embedding-based retrieval pipeline over property facts, FAQs, and response templates; combined it with intent classification and confidence-based routing to decide when to respond, follow a structured workflow, or ask staff for help.
- Tested the workflow on 100+ real guest conversations before deployment. The system automated responses for approximately 80% of eligible inquiries, with human escalation for ambiguous, maintenance, damage, and policy-sensitive requests.

## Selected Work

### Sparse Adapter Model Support for llama.cpp

**C++ · Python · GGML · GGUF · PyTorch**

[Implementation note](https://github.com/nganhuongg/ai301-github-contribution/blob/main/README.md) · [Pull request](https://github.com/ggml-org/llama.cpp/pull/25971)

Worked on the path from Hugging Face model weights to C++ inference for sparse adapter architectures.

- Extended HF-to-GGUF conversion, architecture metadata, and tensor loading.
- Implemented sparse expert computation graphs and checked outputs against a PyTorch reference, with regression tests for existing dense and MoE model paths.

### AI Navigation SDK

**Python · FastAPI · TypeScript · Dijkstra · OCR · Speech APIs**

[GitHub repository](https://github.com/nganhuongg/AI-Navigation-SDK) · [View case study](https://nganhuongg.github.io/portfolio/projects/navigation-sdk.html)

A hospital journey assistant for elderly and mobility-impaired patients, combining OCR intake, Vietnamese voice assistance, care checklists, and indoor navigation.

- Implemented Dijkstra routing on a manually modeled multi-floor hospital graph, with elevator-prioritized paths for wheelchair users.
- Connected OCR extraction to user confirmation and journey updates, using shared session state to keep the assistant, checklist, and navigation in sync.
- Evaluated OCR and intent recognition on sample hospital forms and navigation queries. Runner-up at the Vietnamese National Student HackAIthon 2026.

### PokéScout — Reliable Agentic Marketplace System

**Python · FastAPI · Next.js · SQLite · Gemini · AgentField · Tavily · Playwright · Daytona**

[GitHub repository](https://github.com/kh268/pokescout-agent) · [View case study](https://nganhuongg.github.io/portfolio/projects/pokescout.html)

An AI-assisted marketplace system that helps collectors of Japanese Pokémon cards identify cards, compare listings, and find purchase plans within their budgets.

- Built a card-identification and market-research pipeline using Gemini, AgentField, and Tavily, with source-backed listing extraction from Mercari and Rakuma.
- Implemented deterministic offer validation and constrained optimization to select the combination fulfilling the most requested cards while preserving the user's cash reserve.
- Built persistent job state, streamed progress, and tested explicit authorization, duplicate prevention, and receipt-based recovery against a synthetic marketplace. Passed 136 Python tests; live marketplace checkout is not implemented.

### VietFin Program QA — Auditable Financial Reasoning Agent

**Python · Qwen · SGLang · Modal · Program Synthesis**

[Technical report](https://github.com/nganhuongg/self-improving-finance-agent)

An auditable program-synthesis system for answering Vietnamese financial questions over narrative reports and tables.

- Built an eight-operation executable language, with strict program extraction and deterministic execution to separate financial reasoning from calculation.
- Developed an iterative evaluation and reflection loop that compares prompt and few-shot strategies, analyzes failure modes, and retains the best validated strategy.
- Reached a reported 61.7% accuracy on a fixed 240-example development subset, compared with a 42% reference baseline.

### TraceForge — Multi-Agent Decision Provenance Platform

**Python · Neo4j · AWS Strands Agents · FastAPI · Next.js**

[GitHub repository](https://github.com/ElijahUmana/traceforge)

A multi-agent credit-decision platform that captures agent reasoning, tool calls, and costs in a traceable provenance graph for auditing and debugging.

- Contributed to a Neo4j-based provenance pipeline tracking cross-agent events, tool calls, and execution costs, with SHA-256 hash chains for tamper detection.
- Worked on trace reconstruction and audit workflows, with live SSE streaming and a dashboard for visualizing agent decisions and execution timelines.

## More Projects

| Project | Focus |
| --- | --- |
| [Teacher Allocation Optimization System](https://github.com/tony-buildd/Soda-hack) | C++ min-cost max-flow solver; approximately 40% reduction in total travel distance against a greedy baseline in tested simulated scenarios |
| [Vietnamese–English Speech Translation](https://github.com/nganhuongg/vietnamese-english-direct-translaction) | Whisper and LoRA, direct speech translation, decoding experiments, and error analysis |
| [Environmental Dashboard](https://github.com/kh268/urban-planner) | Satellite and census data analysis across 101 Bay Area cities |
| [Business Forecasting](https://github.com/nganhuongg/business-data-analysis-and-prediction) | Time-series features, leakage prevention, expanding-window validation |
| [Music Recommendation](https://github.com/nganhuongg/applied-ai-music-recommendation-system) | Retrieval and personalized ranking over 81k songs, with cold-start handling |

## 💬 Connect

I'm happy to talk about algorithms, inference systems, parallel computing, or learning quantum computing from a CS and mathematics perspective.

[LinkedIn](https://www.linkedin.com/in/nganhuongnguyenn) · [Email](mailto:nganhuong.nguyenn@gmail.com)
