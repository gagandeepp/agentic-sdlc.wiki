# Milestones

Each milestone ends green (CI passing) and demoable. Milestones are grouped into implementation plans. Each plan is written against the code the previous plan produced, and lives in `docs/superpowers/plans/`.

| # | Milestone | Plan | Status |
|---|---|---|---|
| 1 | Skeleton | [Plan 1: Foundation](https://github.com/gagandeepp/agentic-sdlc/blob/main/docs/superpowers/plans/2026-10-13-plan-1-foundation.md) | ✅ Done ([PR #2](https://github.com/gagandeepp/agentic-sdlc/pull/2)) |
| 2 | Event core | [Plan 1: Foundation](https://github.com/gagandeepp/agentic-sdlc/blob/main/docs/superpowers/plans/2026-10-13-plan-1-foundation.md) | ✅ Done ([PR #2](https://github.com/gagandeepp/agentic-sdlc/pull/2)) |
| 3 | Agent layer | [Plan 2: Agent layer](https://github.com/gagandeepp/agentic-sdlc/blob/main/docs/superpowers/plans/2026-10-13-plan-2-agent-layer.md) | ✅ Done ([PR #3](https://github.com/gagandeepp/agentic-sdlc/pull/3)) |
| 4 | Orchestrator, single dev | [Plan 3: Orchestrator](https://github.com/gagandeepp/agentic-sdlc/blob/main/docs/superpowers/plans/2026-10-13-plan-3-orchestrator.md) | ✅ Done ([PR #4](https://github.com/gagandeepp/agentic-sdlc/pull/4), follow-ups [PR #5](https://github.com/gagandeepp/agentic-sdlc/pull/5)) |
| 5 | Parallel devs | Plan 4: Parallel devs | 🔵 Planning |
| 6 | GUI polish | Plan 5: GUI polish | ⚪ Not started |
| 7 | Ship | Plan 6: Ship | ⚪ Not started |

M3 and M4 are planned together in the [M3/M4 overview](https://github.com/gagandeepp/agentic-sdlc/blob/main/docs/superpowers/plans/2026-10-13-m3-m4-overview.md). M5 and M6 are planned together in an M5/M6 overview; they ship one after the other, M5 first.

---

## M1: Skeleton
**Goal:** a runnable, CI-checked monorepo.
- FastAPI app with `/api/health` (reports MongoDB reachability).
- Vite + React + TypeScript shell with routing and a Tailwind dark theme.
- `docker compose up` brings up `api`, `web` (nginx), and `mongo`.
- GitHub Actions CI: ruff, mypy, eslint, tsc, pytest, vitest, docker build.

**Done when:** `docker compose up` serves the shell at `localhost:5173`, health reports `ok`, and CI is green.

## M2: Event core
**Goal:** the event contract that live view, replay, metrics, and tests all build on.
- Pydantic event models (envelope + typed payloads), with TypeScript types generated from them. CI fails if the generated types are stale.
- MongoDB event store with a per-run monotonic `seq` and a run projection (status, phase, spend, tokens).
- EventBus: append-then-fan-out, plus gap-free subscribe (catch up from Mongo, then live).
- SSE endpoint with `Last-Event-ID` resume and keep-alive pings.
- SPA: an idempotent event reducer, a virtualized timeline, and a runs list, all driven by a scripted fake run.

**Done when:** starting a demo run in the GUI streams a full scripted SDLC run into the timeline, a reload resumes without gaps or duplicates, and the reducer totals match the fixture.

## M3: Agent layer
**Goal:** real Claude agents emitting events.
- `AgentRunner` wraps Agent SDK sessions and maps SDK messages to events (text, thinking, tool calls/results).
- CredentialProxy: agents get a placeholder token; the proxy injects the real key, meters exact tokens and cost per request, and enforces a hard budget cap.
- Agents run as a separate `agent` uid with an allowlisted environment, so they can't read keys.
- NeMo Guardrails checks every Bash command and scans tool results for prompt injection; file tools are confined to the workspace.
- Role definitions (YAML + prompts) and structured-output artifact contracts.

**Done:** [PR #3](https://github.com/gagandeepp/agentic-sdlc/pull/3). The live probe against the real API hasn't been run yet (it needs a key in `.env`).

## M4: Orchestrator, single dev
**Goal:** a requirement in, a pull request out.
- Full state machine: BA → gate → Architect → gate → Dev → Review ⇄ fix → QA ⇄ fix → DevOps → release gate.
- Gates: Approve / Request changes / Edit / Abort. Loop limits and agent failures escalate to a gate.
- Budget and wall-clock guardrails (gate waits excluded). INTERRUPTED/resume at durable checkpoints.
- GitOps: clone, push, draft PR, and CI status polling. The GitHub token is never exposed to agents, and the git dir lives outside their reach.
- NeMo input rails on the requirement and gate feedback (a metered Claude Haiku "guardrails" agent), and publish rails that strip secrets from everything sent to GitHub.
- A keyless scripted demo run, and a minimal GUI to start runs, decide gates, and abort/resume.

## M5: Parallel devs
**Goal:** several Dev agents working at the same time.
- Task DAG scheduler (`depends_on` + file-overlap serialization), up to N devs in git worktrees.
- Ordered merges into the run branch; an Integrator agent resolves conflicts.

## M6: GUI polish
**Goal:** the mission-control experience.
- React Flow graph with animated handoff packets, loop counters, and per-node status and context bars.
- Metrics strip, an inspector drawer with per-turn token and context charts, and the gate panel with a markdown editor.
- Run history, run comparison (2–4 runs), and a replay player (1–16×, scrubber).

## M7: Ship
**Goal:** public, free hosting plus portfolio polish.
- API on GCP Cloud Run, DB on MongoDB Atlas M0, SPA on Vercel. Deployed via GitHub Actions (Workload Identity Federation).
- Hosted-mode hardening: BYO keys held in memory only, one live run at a time, per-IP rate limit, repo size cap.
- Recorded demo runs seeded for keyless replay, plus the README with an architecture diagram and a GIF.
