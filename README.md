# Hi, I'm Harish

### AI Product Engineer · Backend · Cloud & DevOps · Agentic Systems

I build systems that go from a product requirement to something deployed, observable, and documented — backend services, LLM agents with real guardrails, ML pipelines, and the cloud infrastructure underneath them.

Most of my work sits where AI meets production concerns: how an agent's actions get authorized, how a model gets retrained when data drifts, how a canary rollout knows to abort. The projects below are built end-to-end rather than as isolated demos, and each README states plainly what is implemented, what is planned, and where the boundaries are.

---

## What I Work On

**Agentic AI** : LangGraph state machines, tool-calling loops, policy-gated actions, human approval gates, LLM-as-judge evaluation, multi-provider abstraction

**Backend Systems** : FastAPI services, REST + WebSocket APIs, async SQLAlchemy, request authentication, rate limiting, idempotent side effects

**MLOps** : training pipelines, experiment tracking, model registries, data versioning, drift detection, automated retraining

**Cloud & Platform** : Terraform-provisioned GCP, Kubernetes, Helm, GitOps delivery with ArgoCD, progressive rollouts gated on live metrics

**Product Engineering** : React and Next.js interfaces, design token systems, accessibility, deployment to Vercel and Cloudflare Workers

---

## Engineering Stack

Technologies below appear in source code or configuration in the repositories on this profile.

| Area | |
|---|---|
| **Languages** | Python · TypeScript · SQL · HCL |
| **AI / LLM** | LangGraph · LangChain · ReAct agents · tool calling · parallel graph orchestration · human-in-the-loop interrupts · RAG (ChromaDB) · structured output · input/output guardrails · MCP · OPA-gated agent actions · LLM-as-judge evals · Anthropic / OpenAI / Groq / Gemini / xAI / OpenRouter |
| **ML / MLOps** | XGBoost · scikit-learn · MLflow · DVC · Evidently · Feast · Vertex AI Pipelines |
| **Backend** | FastAPI · Express · WebSockets · SSE streaming · SQLAlchemy (async) · Pydantic · JWT · PostgreSQL · Redis · SQLite |
| **Cloud & Infra** | GCP (Cloud Run, GKE Autopilot, Artifact Registry, GCS, Workload Identity) · Terraform · Docker · Kubernetes · Helm |
| **DevOps** | GitHub Actions · ArgoCD · Argo Rollouts · GitOps · Prometheus · Grafana · Open Policy Agent |
| **Frontend** | React · Next.js · TanStack Start · Vite · Tailwind · Chart.js · Vercel · Cloudflare Workers |

---

## Selected Work

### [FraudGuard — MLOps Platform](https://github.com/thorathharish/mlops-fraud-detection-platform)

An end-to-end ML lifecycle for fraud detection: data versioning, training, registry promotion, serving, drift detection, and automated retraining behind a canary rollout.

**The problem.** A fraud model degrades silently. Retraining it by hand means someone has to notice first, and shipping the new model means risking a bad one in front of live traffic.

**What I built.** A DVC pipeline versions data and training stages. Training logs to MLflow and registers the model under an alias. Evidently compares live feature distributions against a reference snapshot; when enough features drift, a scheduled GitHub Actions workflow retrains, promotes, builds a container, and hands off to a canary deployment. Argo Rollouts holds the canary at 10% while a Prometheus AnalysisTemplate checks p99 latency before allowing promotion.

```
Terraform → GCP · Artifact Registry → ArgoCD app-of-apps → Helm
    → Argo Rollouts canary → Prometheus AnalysisTemplate → promote or abort
```

**Stack** — XGBoost · MLflow · DVC · Evidently · FastAPI · Terraform · GKE Autopilot · Cloud Run · ArgoCD · Argo Rollouts · Helm · Prometheus · Grafana · GitHub Actions

**Why it's interesting** — the rollback path is automated, not documented. It also carries three [Architecture Decision Records](https://github.com/thorathharish/mlops-fraud-detection-platform/tree/main/ADRs) covering the model choice, the drift strategy, and the feature store decision, each with the alternatives that were rejected and why. Trained on a synthetic dataset generated in-repo.

---

### [Research Agent — Parallel Multi-Source Research](https://github.com/thorathharish/Research-Agent)

A LangGraph agent that researches a question across Google, Bing and Reddit concurrently, reads the threads worth reading, and synthesises one grounded answer — streamed live to the browser as each stage lands.

**The problem.** A single search returns SEO listicles. The useful answer is usually split: specs sit on the open web, honest long-term opinions sit in Reddit comment threads. Querying those serially triples the wait for no benefit.

**What I built.** Two fan-out/fan-in stages in a `StateGraph`. Three searches run in parallel, join at a filter step where a cheap model with Pydantic structured output picks which Reddit threads carry substance, then fan out again so each source is analysed in its own context before synthesis. `server.py` streams the run over SSE, bridging the synchronous graph to the async response through a thread pool and `call_soon_threadsafe`, with a 15s heartbeat so long dataset polls don't drop the connection.

**Stack** — LangGraph · LangChain · OpenAI · Bright Data · FastAPI · SSE

**Why it's interesting** — the model tiering is deliberate: four of five LLM calls run on `gpt-4o-mini`, and `gpt-4o` is spent once, on the synthesis step where reconciling conflicting sources actually changes the answer. Analysing each source separately stops a verbose source crowding out a better one.

---

### [Email Agent — Guardrails & Human Approval](https://github.com/thorathharish/Email-Agent)

An email drafting system where the model never gets the last word: every draft passes input screening, priority classification and output validation, and anything above routine stops at a human approver.

**The problem.** Letting an LLM write outbound email is easy. Letting it *send* is the part that needs engineering — the request may carry data that shouldn't leave the building, the draft may come back with a card number, or the message may simply be one a person should sign off on.

**What I built.** A LangGraph workflow with layered guardrails. A deterministic keyword block runs first and can't be prompt-engineered around; then an LLM screener for PII, confidential content and threats; then a regex fallback so screening degrades rather than disappearing when the model call fails. Output is scanned for credentials and length bounds, sending the graph back to regenerate up to three times. The human step is a real `interrupt()` — the run suspends with its state in a checkpointer and resumes via `Command(resume=...)`, rather than being re-run once someone approves.

**Stack** — LangGraph · LangChain · FastAPI · OpenRouter

**Why it's interesting** — priority classification runs rules before the LLM, because that decision determines *who* must approve: routine auto-sends, operational needs a team lead, anything legal or HR-shaped needs a manager. Routing that carries authority should be auditable, not inferred.

---

### [SQL Agent — Retrieval-Augmented Text-to-SQL](https://github.com/thorathharish/SQL-agent)

Ask a sales question in plain English, get the SQL, the rows, a chart and a written answer — with retrieval over schema documentation so the model knows what the columns mean.

**The problem.** Text-to-SQL fails predictably: the model sees column names but not their meaning. It doesn't know revenue is `UnitPrice * Quantity * (1 - Discount)`, or which of two date columns is the sale.

**What I built.** Plain-English schema docs and a business glossary embedded into ChromaDB and retrieved per question, prepended to the prompt before any SQL is written. Generated SQL passes a read-only guard that rejects anything which isn't a single `SELECT`/`WITH` — the prompt asks for SELECT, but a code-level check is what actually prevents a destructive generation. Results render as a table plus a Plotly chart in a Next.js UI.

**Stack** — LangChain · ChromaDB · OpenAI · FastAPI · Next.js · Plotly

**Why it's interesting** — it ships as a chain rather than a ReAct agent, and the README says so and explains why: for single-turn text-to-SQL the reasoning loop spent extra calls rediscovering a schema that already fits in the prompt. The original agent prototype is kept in the repo for the comparison.

---

### [MediBill Pro — Pharmacy POS & Inventory](https://github.com/thorathharish/medibill-pro)

A point-of-sale and inventory system for a retail pharmacy — keyboard-driven billing, transactional stock deduction, GST invoicing, and role-based access control.

**The problem.** A pharmacy counter needs speed and correctness at once. Every second spent reaching for a mouse costs throughput, and a sale that writes a bill but fails to deduct stock silently corrupts inventory.

**What I built.** A keyboard-first billing screen with debounced medicine autocomplete and full cart entry from the keyboard. Bill creation, line-item insertion, and stock deduction run inside a single transaction with rollback. The server re-prices every line from the catalogue and bounds the client-supplied discount, so browser state can never become the billed amount. Two roles are enforced by middleware server-side and mirrored in client route guards. Invoices render to PDF in the browser with an embedded Unicode font so the ₹ glyph survives.

**Stack** — React 18 · Vite · Express · SQLite (sql.js) · JWT · Chart.js · jsPDF · exceljs

**Why it's interesting** — the domain constraints drive the design: `bill_items` denormalises medicine name and batch so a reprinted invoice shows what was actually sold rather than what the catalogue says today, and sql.js was chosen over `better-sqlite3` so installation needs no native build toolchain on a shop machine. The README documents where the boundaries are, including the ones I would fix before real deployment.

---

## Other Work

| Project | What it is |
|---|---|
| [PlatformPilot — Agentic SRE](https://github.com/thorathharish/platformpilot-agentic-sre) | LangGraph agent that investigates Kubernetes incidents with read-only tools, then gates every mutating action behind an Open Policy Agent Rego policy and a human sign-off |
| [SkySecure HR Agent](https://github.com/thorathharish/skysecure-hr-agent) | Recruitment pipeline as five LangGraph agents — résumé scoring, WebSocket technical interviews, ChromaDB retrieval, MCP tool server |
| [SERA Intelligence Platform](https://github.com/thorathharish/client-project) | Real-time behavioural anomaly monitoring — per-entity entropy scoring, authenticated WebSocket streaming, React 19 dashboard |
| [Search AI Agent](https://github.com/thorathharish/Search-AI-Agent) | ReAct agent that searches the web and opens the pages it finds, converting HTML to Markdown so it reads content rather than snippets |
| [iTechie](https://github.com/thorathharish/Freelance-UI) | Deployed Next.js 16 site — [itechie.in](https://itechie.in/) — design-token system, reduced-motion gating on every animation |
| [Boutique](https://github.com/thorathharish/Boutique) | Storefront landing page on TanStack Start with a hand-written drag-scroll carousel, deployed to Cloudflare Workers |

---

## How I Work

```
Understand the problem
        ↓
Design the system and write down the tradeoffs
        ↓
Build the core path first
        ↓
Integrate AI, data, and external services behind clear boundaries
        ↓
Automate infrastructure and deployment
        ↓
Test, observe, and document the limitations honestly
```

A few things I hold to:

- **Constrain what an agent can do in code, not in the prompt.** Prompt instructions are guidance; policy engines and approval gates are enforcement.
- **Automate the rollback, not just the deploy.** A pipeline that can only move forward isn't finished.
- **Write down rejected alternatives.** An ADR that only records the decision loses the reasoning that made it a decision.
- **State the limitations in the README.** Knowing where a system stops is part of understanding it.
- **Simple before clever, reproducible before fast.**

---

## Currently Exploring

Agentic system design and evaluation · LLM gateway patterns and cost observability · GitOps and progressive delivery · platform engineering · production ML operations

---

## Contact

**LinkedIn** : [@harish-shankar-thorath]([https://itechie.in/](https://www.linkedin.com/in/harish-shankar-thorath-7b776722a/))
**GitHub** : [@thorathharish](https://github.com/thorathharish)

