# Agent Ops Discipline

**Field-tested operating discipline for running AI agents on real work — real money, real projects, real consequences.**

Most agent frameworks tell you how to make agents *act*. This repo is about how to keep them from acting *wrong*: hallucinating numbers, forgetting decisions, exceeding authority, silently failing, and confidently reporting work that never happened.

These protocols were not designed on a whiteboard. They were extracted from two months of running a multi-agent operation (one lead agent coordinating several specialist models and scheduled jobs) across trading research, content production, and household IT — where every rule below exists because its absence caused a real, dated failure.

## What's inside

| Document | Problem it solves |
|---|---|
| [Memory & Anti-Hallucination Protocol](docs/memory-anti-hallucination.md) | Agents forget decisions and invent numbers. Externalize state, check files before speaking, no unsourced number enters a conclusion. |
| [Delegation Rules](docs/delegation-rules.md) | Sub-agents guess their boundaries. Every work order carries a **Never** line; autonomy is earned by counted clean runs, not vibes. |
| [Defect Discovery Audit](skills/defect-discovery-audit/SKILL.md) | "I read the code, looks fine" misses state-transition and timing defects. Multi-method audit with mandatory coverage-gap declaration. |
| [Verification & Correction Protocol](docs/verification-correction.md) | The four agent failure modes — bad numbers, broken discipline, false memory, sycophancy — and the correction ritual for each. |

## Core principles

1. **State lives in files, not in chat.** The conversation is a disposable carrier. Decisions are written down before they are spoken.
2. **"I don't know" is a legal answer.** Filling a data gap with fluent text is treated as fabrication.
3. **Every load-bearing number carries a source and a timestamp.** Unsourced numbers are quarantined as *unverified* and never enter a decision chain.
4. **Outside results are unverified input, not conclusions.** Work from other agents/models is recomputed against primary sources before use.
5. **Autonomy is quantified.** A routine action must run clean at least 3 times under review before it graduates to no-review. Sending, refunds, and deletion never graduate.
6. **Missing source = say so. Nothing new = leave a trace.** Silent failure and "nothing happened" must be distinguishable.
7. **Every delegation carries a Never line.** Name, role, this task, and what it must *never* do — including content red lines — written into every single work order.

## Who this is for

Anyone running coding agents (Codex, Claude Code, etc.), multi-model pipelines, or scheduled agent jobs where a confident wrong answer costs more than a slow right one.

## Status

Actively maintained. Rules are added only after they have been paid for by a real failure, and each rule keeps its origin story so future readers know what it defends against.

## License

MIT
