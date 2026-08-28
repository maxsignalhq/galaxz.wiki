# Galaxz

**Galaxz** is an open-source AI operating system for multi-agent orchestration — a coordination layer, in the spirit of Linux for servers or Kubernetes for containers, that routes work between specialized AI agents, tracks what happened, and learns from it over time.

Agents register their skills with a registry. An orchestrator routes incoming tasks to the right agent based on capability and confidence. Every completed task emits a feedback event that a data refinery uses to improve future routing. The whole platform boots behind a single `docker compose up`.

> This wiki describes the shipped **v1.0.0** release. See [`RELEASE.md`](https://github.com/maxsignalhq/galaxz/blob/main/RELEASE.md) in the repo for the canonical release notes.

---

## Architecture

```mermaid
flowchart TD
    Client[Client Request] --> Andromeda[Andromeda — Orchestrator]
    Andromeda -- queries --> Pulsar[Pulsar — Agent Registry]
    Andromeda -- routes via --> Aether[Aether — Redis Streams]
    Aether --> Vega[Vega — QA Agent]
    Aether --> Rigel[Rigel — Engineering Agent]
    Vega --> Aether
    Rigel --> Aether
    Aether -- feedback event --> Orion[Orion — Data Refinery]
    Orion --> Datasets[Fine-tuning datasets / routing heuristics]
    Prism[Prism — Operator UI] -.-> Andromeda
```

**Boot order:** Aether (Redis) → Pulsar → agents (Vega, Rigel register with Pulsar on init) → Orion (subscribes to feedback) → Andromeda (starts routing once at least one agent is registered).

---

## The Systems

Every system name is an astronomical object — intentional and permanent.

| System | Role | Status |
|---|---|---|
| **Galaxz** | Platform / container | v1.0 ✓ |
| **Andromeda** | Orchestrator — routes tasks to capable agents via a LangGraph state machine, manages escalation and the human review queue | v1.0 ✓ |
| **Vega** | QA Agent — turns requirements into test cases, executes test runs, produces structured bug reports | v1.0 ✓ |
| **Rigel** | Engineering Agent — generates code, writes tests, refactors, scaffolds projects, reviews PRs, triages debug traces. Includes an execution sandbox that runs generated code in an isolated container | v1.0 ✓ |
| **Orion** | Data Refinery — ingests feedback events from every completed task, produces fine-tuning datasets and routing heuristics | v1.0 ✓ |
| **Pulsar** | Agent Registry — maintains a live skill manifest for every registered agent | v1.0 ✓ |
| **Aether** | Message Bus — Redis Streams backbone carrying tasks, results, and feedback events | v1.0 ✓ |
| **Prism** | Operator UI — React/Vite workspace for submitting tasks, reviewing escalations, approving fine-tune candidates, inspecting agent health | v1.0 ✓ (runs standalone, not yet in `docker-compose.yml`) |
| **Forge** | Agent/skill scaffolding — `POST /forge/agent` and `POST /forge/skill` generate boilerplate for a new community agent or skill | v1.0 ✓ |

---

## Core Contracts

Three data shapes are the constitution of Galaxz — every agent speaks these, nothing bypasses them.

### Task Contract

```python
TaskContract:
    task_id: UUID
    origin: str                   # who sent this
    skill: str                    # which registered skill this targets
    payload: dict                 # the actual work
    confidence_threshold: float   # 0.0–1.0, caller-supplied completion cutoff
    deadline_ms: int | None
    workspace_root: str | None    # set by Andromeda when workspace mode is enabled
    output_path: str | None       # caller-specified output filename
    created_at: datetime
```

### Skill Contract (Pulsar Registry)

```python
SkillManifest:                    # registered with Pulsar on agent startup
    agent_id: str
    agent_name: str
    version: str
    skills: list[SkillDefinition]
    health_endpoint: str
    registered_at: datetime
    heartbeat_interval_s: int

SkillDefinition:                  # one entry per skill
    skill_id: str
    description: str
    input_schema: dict
    output_schema: dict
    avg_confidence: float
    avg_latency_ms: int
```

### Refinery Feedback Event (Orion)

```python
FeedbackEvent:                    # what Orion actually ingests/curates
    task_id: UUID
    task_category: str
    agent_id: str
    outcome: "completed" | "failed" | "escalated" | "corrected" | "approved" | "rejected"
    confidence_score: float
    input_hash: str
    agent_output: dict
    human_correction: dict | None
    human_verified: bool
    latency_ms: int
    timestamp: datetime
```

---

## Quickstart

```bash
cp .env.example .env          # add your ANTHROPIC_AUTH_TOKEN, etc.
docker compose up --build -d  # boots Aether, Pulsar, Andromeda (Vega/Rigel run in-process)
```

Run a task via the CLI:

```bash
docker compose exec galaxz python -m galaxz.cli route \
  --skill rigel.skill.code_generation \
  --payload '{"spec": "validate email address", "language": "python"}'
```

Run Vega/Rigel as standalone distributed services (optional):

```bash
docker compose --profile distributed-agents up --build
```

Run the Prism UI (not yet containerized — run it separately):

```bash
cd prism && npm install && npm run dev   # http://localhost:5173
```

---

## API Surface (Andromeda)

Selected endpoints exposed by `services/andromeda_service.py`:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/task` | Submit a task; routes to the matching agent, returns result + confidence |
| `GET` | `/health`, `/status` | Service and dependency health (always public, no auth) |
| `GET` | `/agents` | List registered agents |
| `GET` | `/review/queue` | Tasks escalated for human review |
| `GET` | `/tasks/recent`, `/tasks/stats`, `/tasks/throughput` | Task history and metrics |
| `GET` | `/orion/status`, `/orion/analytics` | Data refinery status |
| `GET` | `/finetune/candidates` | Fine-tune candidate queue |
| `POST` | `/forge/agent`, `/forge/skill` | Scaffold a new community agent/skill |

---

## Authentication

Auth is **opt-in**, off by default:

- If `GALAXZ_API_KEY` is unset, all endpoints are open (local dev mode).
- If set, requests must send `Authorization: Bearer <key>` — except a fixed set of read-only routes (`/health`, `/status`, `/agents`, `/tasks/recent`, `/tasks/stats`, `/review/queue`, `/orion/status`), which stay public regardless.
- It's a single shared static key, not per-user auth — don't expose an instance to the public internet without a reverse proxy in front of it.

See [`docs/decisions/auth-boundary.md`](https://github.com/maxsignalhq/galaxz/blob/main/docs/decisions/auth-boundary.md) for the full model.

## Known Limitations (v1.0)

- **No multi-tenancy** — all agents, tasks, and data share a single workspace.
- **Single-node only** — registry, message bus, and agent processes run on one host.
- **Minimal auth** — a single shared static key, no accounts, roles, OAuth, or audit logging.
- **Orion curates, doesn't train** — fine-tuning dataset generation and candidate detection are implemented; actually executing training runs is not.

---

## Repository Layout

```text
galaxz/
├── core/            # contracts, aether client, llm provider, pulsar registry
├── agents/          # andromeda (orchestrator), vega (QA), rigel (engineering)
├── orion/           # data refinery — ingestion, curation, heuristics
├── services/        # FastAPI service wrappers used by docker-compose
├── workspace/        # per-task output path handling
├── prism/           # React/Vite operator UI
├── evals/           # deterministic evaluation harness
├── config/          # provider, agent, and workspace configuration
├── test/            # test suite
├── boot.py          # ordered system startup
└── docker-compose.yml
```

---

## Contributing

See [`CONTRIBUTING.md`](https://github.com/maxsignalhq/galaxz/blob/main/CONTRIBUTING.md). Licensed under [MIT](https://github.com/maxsignalhq/galaxz/blob/main/LICENSE).
