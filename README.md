# Mission Control — agentic operating system architecture

Personal-scale AI-native operating system coordinating autonomous agents across an 11-project portfolio. Designed and built by [Will Mather](https://linkedin.com/in/willmather) as the orchestration layer for a multi-business operator stack.

This repo is the **architecture overview**. Production code lives in a private infrastructure repo.

## What it is

Mission Control is a cross-system orchestrator for a fleet of AI agents, scheduled jobs, monitoring surfaces, and project state. It treats personal infrastructure as a product: status predicates, evaluation harnesses, phased rollouts, drift detection.

Three observations drove the design:

1. **The dead monitor problem.** When monitoring fails silently, you have no signal that you have no signal. Predicate-reality parity audits catch this.
2. **The agentic accumulation trap.** Without a promotion-or-sunset gate, agent fleets accumulate broken automation. The probation system filters at the skill level.
3. **The leverage layer.** A real operating system enables shipping downstream business products in a fraction of the time they would take without the agent fleet.

## Architecture

```
                          ┌─────────────────────┐
                          │  Mission Control    │
                          │  (Next.js dashboard)│
                          │  - status predicates│
                          │  - cross-system view│
                          │  - decision queue   │
                          └──────────┬──────────┘
                                     │
                ┌────────────────────┼────────────────────┐
                │                    │                    │
       ┌────────▼────────┐  ┌────────▼────────┐  ┌────────▼────────┐
       │ Hermes          │  │ Claude Code     │  │ Multi-Model     │
       │ scheduled-job   │  │ + 200-skill     │  │ Router          │
       │ runner          │  │ custom stack    │  │ (Anthropic,     │
       │ (30+ daily      │  │ (operator IDE)  │  │  OpenAI, Google,│
       │  workflows)     │  │                 │  │  ElevenLabs)    │
       └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
                │                    │                    │
                └────────────────────┼────────────────────┘
                                     │
                          ┌──────────▼──────────┐
                          │  Heartbeat audits   │
                          │  (predicate-reality │
                          │   parity, daily)    │
                          └─────────────────────┘
```

## Component breakdown

| Component | Purpose | Stack |
|---|---|---|
| Mission Control | Cross-system orchestrator, status predicates, decision queue | Next.js + Supabase + Vercel |
| Hermes | Scheduled-job runner, 30+ autonomous workflows daily | Self-hosted VPS, cron-driven, gateway architecture |
| Custom skill stack | 200+ reusable agentic skills with built-in evaluation | Claude Code, markdown skill format |
| Multi-Model Router | Cross-vendor LLM routing with head-to-head evals | Anthropic + OpenAI + Google + ElevenLabs APIs |
| Heartbeat audits | Daily drift detection between monitored systems and their monitors | Cron + predicate contract tests |

## Design principles

- **Predicate-reality parity.** Every autonomous system has a contract predicate that asserts what "healthy" looks like. The predicate updates in the same commit as any change to the underlying system. Drift between predicate and reality is treated as a P1 bug.
- **Dead monitor as default expectation.** New monitoring code must answer: who watches the watcher? If the monitor fails silently, what alerts on that? Three layers always wire: heartbeat + daily audit + synthetic deploy gate.
- **Promote or sunset.** No agent stays in the fleet without proof of work. The probation system (see [agentic-evaluation-framework](https://github.com/mavericksolutions7/agentic-evaluation-framework)) handles this gate.
- **Operate at the edges, not the center.** The orchestrator does the minimum work needed to surface decisions; agents do the work; the operator (human) makes the calls.

## Result

The operating system has enabled shipping multiple downstream business products (content sites, e-commerce, SaaS, newsletters) in parallel that would not have been possible without the agent fleet. Concrete examples:

- A pSEO infrastructure shipped 60+ city pages in a weekend.
- A SaaS-to-content pivot executed across 10 commits in one session.
- A breaking-news content cascade refreshed 7 surfaces in 90 minutes.

The agents do the work. The operator directs the strategy.

## Status

Production for 18+ months. No silent-failure incidents in six months of structured drift-detection auditing.

## Related repos

- [agentic-evaluation-framework](https://github.com/mavericksolutions7/agentic-evaluation-framework) — the 3-cycle probation pattern that gates every skill before it joins the fleet
- [multi-model-router](https://github.com/mavericksolutions7/multi-model-router) — cross-vendor LLM routing with head-to-head evals

## Contact

Built and maintained by Will Mather. For deeper architectural conversation or read-access to production code, reach out via [LinkedIn](https://linkedin.com/in/willmather).
