# Hi, I'm Harish

### AI Product Engineer · Backend · Cloud & DevOps · Agentic Systems

I build systems that go from a product requirement to something deployed, observable, and documented — backend services, LLM agents with real guardrails, ML pipelines, and the cloud infrastructure underneath them.

Most of my work sits where AI meets production concerns: how an agent's actions get authorized, how a model gets retrained when data drifts, how a canary rollout knows to abort. The projects below are built end-to-end rather than as isolated demos, and each README states plainly what is implemented, what is planned, and where the boundaries are.

---

## What I Work On

**Agentic AI** — LangGraph state machines, tool-calling loops, policy-gated actions, human approval gates, LLM-as-judge evaluation, multi-provider abstraction

**Backend Systems** — FastAPI services, REST + WebSocket APIs, async SQLAlchemy, request authentication, rate limiting, idempotent side effects

**MLOps** — training pipelines, experiment tracking, model registries, data versioning, drift detection, automated retraining

**Cloud & Platform** — Terraform-provisioned GCP, Kubernetes, Helm, GitOps delivery with ArgoCD, progressive rollouts gated on live metrics

**Product Engineering** — React and Next.js interfaces, design token systems, accessibility, deployment to Vercel and Cloudflare Workers

---

## Engineering Stack

Technologies below appear in source code or configuration in the repositories on this profile.

| Area | |
|---|---|
| **Languages** | Python · TypeScript · SQL · HCL |
| **AI / LLM** | LangGraph · LangChain · tool calling · RAG (ChromaDB) · MCP · OPA-gated agent actions · LLM-as-judge evals · Anthropic / OpenAI / Groq / Gemini / xAI |
| **ML / MLOps** | XGBoost · scikit-learn · MLflow · DVC · Evidently · Feast · Vertex AI Pipelines |
| **Backend** | FastAPI · Express · WebSockets · SQLAlchemy (async) · Pydantic · JWT · PostgreSQL · Redis · SQLite |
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

### [PlatformPilot — Agentic SRE](https://github.com/thorathharish/platformpilot-agentic-sre)

An LLM agent that investigates Kubernetes incidents using read-only tools, then requires policy approval and a human sign-off before it changes anything.

**The problem.** An agent with cluster credentials is a liability. The interesting engineering isn't getting the model to call `kubectl` — it's constraining what happens next.

**What I built.** A LangGraph graph: a planner drafts an approach, an executor runs a bounded tool-calling loop over 12 tools, a critic reviews the findings, and an Open Policy Agent gate evaluates the proposed action against a Rego policy before a human approval step. Ten tools are read-only (pod state, logs, events, node metrics, Prometheus, Loki); two mutate and are gated.

```
planner → executor (tool loop, max 5) → critic → OPA gate → human approval → apply
```

**Stack** — LangGraph · LangChain · FastAPI · Open Policy Agent (Rego) · Kubernetes · Streamlit · Docker Compose · Groq / OpenAI / Anthropic / Gemini

**Why it's interesting** — the policy layer is a real Rego document with namespace allow-lists, protected-namespace denials, and a risk tier, not a prompt instruction. There's also an evaluation harness that scores agent runs with an LLM judge across correctness, safety, completeness, and clarity. The README documents where the guardrails are still incomplete.

---

### [SkySecure HR Agent](https://github.com/thorathharish/skysecure-hr-agent)

A recruitment pipeline built as five LangGraph agents behind a FastAPI backend — résumé scoring, technical interview, HR screening, scheduling, and a grounded chatbot.

**The problem.** Recruitment is a stateful, multi-stage workflow with humans in the middle. A single prompt doesn't model it; each stage needs its own state, its own persistence, and its own failure behaviour.

**What I built.** Five `StateGraph` agents, each with an explicit node graph and typed state. An ATS agent parses résumés and scores them against a weighted rubric of semantic similarity, skill match, and experience. A live interview runs over a WebSocket with per-question deadlines. A chatbot answers pipeline questions grounded in database context. Retrieval runs on ChromaDB with sentence-transformer embeddings, and outbound email is idempotent via a deduplication key.

**Stack** — LangGraph · FastAPI · WebSockets · SQLAlchemy (async) · ChromaDB · MCP · Anthropic / OpenAI · SQLite

**Why it's interesting** — the ATS scoring is explicit and auditable rather than a single "rate this candidate" call, and every stage transition is persisted as a pipeline event. Also ships an MCP server exposing the pipeline as tools.

---

### [SERA Intelligence Platform](https://github.com/thorathharish/client-project)

A real-time behavioural anomaly monitoring platform — synthetic event streams across four domains, scored by a sliding-window entropy engine and streamed to a React dashboard.

**The problem.** Detecting that an entity's behaviour has changed, without a labelled dataset telling you what "changed" looks like.

**What I built.** A Shannon-entropy engine over a rolling window per entity, flagging entities whose entropy z-score spikes against their own history. A FastAPI backend with API-key middleware, per-client rate limiting, and authenticated WebSocket streaming to a React 19 dashboard, all behind an nginx-proxied Docker Compose stack with PostgreSQL.

**Stack** — FastAPI · PostgreSQL (async) · React 19 · Vite · WebSockets · Docker Compose · nginx · pytest

**Why it's interesting** — the API hardening is tested rather than assumed: the suite covers auth rejection, WebSocket authentication, rate-limit behaviour, and middleware ordering. All data is synthetic, and the platform ships with a research-stage PyTorch stack that is clearly separated from the live prediction path.

---

### [MediBill Pro — Pharmacy POS & Inventory](https://github.com/thorathharish/medibill-pro)

A point-of-sale and inventory system for a retail pharmacy — keyboard-driven billing, transactional stock deduction, GST invoicing, and role-based access control.

**The problem.** A pharmacy counter needs speed and correctness at once. Every second spent reaching for a mouse costs throughput, and a sale that writes a bill but fails to deduct stock silently corrupts inventory.

**What I built.** A keyboard-first billing screen with debounced medicine autocomplete and full cart entry from the keyboard. Bill creation, line-item insertion, and stock deduction run inside a single transaction with rollback. The server re-prices every line from the catalogue and bounds the client-supplied discount, so browser state can never become the billed amount. Two roles are enforced by middleware server-side and mirrored in client route guards. Invoices render to PDF in the browser with an embedded Unicode font so the ₹ glyph survives.

**Stack** — React 18 · Vite · Express · SQLite (sql.js) · JWT · Chart.js · jsPDF · exceljs

**Why it's interesting** — the domain constraints drive the design: `bill_items` denormalises medicine name and batch so a reprinted invoice shows what was actually sold rather than what the catalogue says today, and sql.js was chosen over `better-sqlite3` so installation needs no native build toolchain on a shop machine. The README documents where the boundaries are, including the ones I would fix before real deployment.

---

### [iTechie — Engineering Site](https://github.com/thorathharish/Freelance-UI)

A deployed Next.js 16 marketing site — [live](https://freelance-ui-neon.vercel.app).

Built around a design-token system feeding CSS custom properties, with accessibility treated as a requirement rather than a pass: a skip link, labelled landmark regions, and `useReducedMotion()` gating every animation so the whole site degrades cleanly for users who ask for less motion.

**Stack** — Next.js 16 · React 19 · Tailwind v4 · Framer Motion · TypeScript · Vercel

---

### [Boutique](https://github.com/thorathharish/Boutique)

A responsive storefront landing page on TanStack Start, deployed to Cloudflare Workers.

Includes a hand-written drag-scroll carousel with pointer tracking and scroll-affordance state, and a content model that resolves six occasions across three audiences to eighteen curated images from a single interaction surface.

**Stack** — TanStack Start · React 19 · Tailwind v4 · TypeScript · Cloudflare Workers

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

**Portfolio** — [itechie.in](https://itechie.in/)
**GitHub** — [@thorathharish](https://github.com/thorathharish)
