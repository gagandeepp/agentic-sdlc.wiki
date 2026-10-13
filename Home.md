# agentic-sdlc

A team of Claude agents (BA → Architect → parallel Devs → Integrator → Reviewer → QA → DevOps) takes a free-text requirement to a GitHub pull request, the way a manual SDLC does, with human approval gates. A React "mission control" GUI shows the run live: an animated agent graph, every message and tool call passed between agents, and per-agent, per-turn metrics (context fill, input/output/cache tokens, cost).

- **Design spec (source of truth):** [docs/superpowers/specs/2026-10-13-agentic-sdlc-design.md](https://github.com/gagandeepp/agentic-sdlc/blob/main/docs/superpowers/specs/2026-10-13-agentic-sdlc-design.md)
- **Design discussion:** [Discussion #1](https://github.com/gagandeepp/agentic-sdlc/discussions/1)
- **Roadmap:** [[Milestones]]

## Stack at a glance

| Layer | Choice |
|---|---|
| Agents | Claude Agent SDK (Python); Opus for Architect and Reviewer, Sonnet for BA, Dev, Integrator, and QA, Haiku for DevOps |
| Backend | FastAPI, event-sourced asyncio state machine, SSE |
| Store | MongoDB (Docker locally, Atlas M0 when hosted) |
| Frontend | React + Vite + TypeScript, React Flow, Recharts, Tailwind |
| Hosting | Vercel (SPA) + GCP Cloud Run (API) + MongoDB Atlas; `docker compose up` locally |
