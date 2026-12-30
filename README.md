<!-- Megacycle — white-label. No personal or company identifiers in this file by design. -->

<p align="center">
  <img src="assets/hero.svg" alt="Megacycle" width="100%">
</p>

<h1 align="center">🔁 Megacycle</h1>

Turn a quick inspection of a code project into a ranked maintenance list. Each suggestion includes a reason, so a team can decide which checks or missing files deserve attention first.

## Which part of the project needs maintenance first?

Imagine three JavaScript files and only one matching test file. The sample check flags the other two and proposes adding tests. On later passes, the backlog shows how often that same suggestion has appeared.

- **Plan a maintenance session** — Review the counts of unfinished notes and missing tests. Turn the most relevant findings into specific issues for the next sprint.
- **Prepare a new project** — Check whether the project has instructions and an automated test workflow. Catch gaps before inviting another contributor.

> [!TIP]
> Run `node examples/demo.cjs` in a fresh copy. Compare `top backlog` across the three rounds and watch the `seen` count.

The test check matches filenames. It can miss tests with unusual names and cannot measure how much code those tests actually exercise.

## Spot a setup guide that never explains how to start

An assistant asked about a release checklist may see that a README exists and move on. New contributors can still get stuck if the file contains only a title and installation command.

**Worked example** — Point the documentation check at a practice project with a recent eight-line README. Inspect the `doc-freshness` suggestion for a quick start, examples and project layout. Add a worked example and troubleshooting notes so the guide has at least 20 lines. Rerun the scan and check that the new results no longer flag it for length.

**What you gain** — A maintainer gets a specific reason to inspect the guide. Ask a newcomer to follow the instructions to judge whether the change helped.

**When to keep it simple** — For one document, read it directly. The line count is a rough signal and cannot assess clarity.

[Compare related tools](../../../genesis-suite/blob/codex/initial-release/TOOLS.md) · [Test against your current workflow](../../../genesis-suite/blob/codex/initial-release/WORKFLOWS.md)

<details>
<summary><strong>Technical overview</strong></summary>

<p align="center">
  <b>Point it at your project and it runs a fleet of cheap health scanners in parallel, predicts what to build next, and grows its own checklist over time.</b><br>
  <sub>Megacycle is a continuous self-improvement engine for a codebase. Each round it runs a fleet of tiny, $0, local scanners in parallel — test coverage, doc freshness, dependency drift, TODO/FIXME debt, untested files — each of which reads real on-disk state and PREDICTS the highest-leverage builds to do next. Predictions merge into a ranked, deduplicated backlog; anything that keeps recurring is PROMOTED into a new standing scanner, so the checklist grows itself. Scanners are just objects with scan() and predict(); bring your own, and plug in any LLM to enrich predictions. Runs once, N rounds, or forever.</sub>
</p>

</details>

<p align="center">
<img src="https://img.shields.io/badge/license-MIT-5EC8B8" alt="MIT">
<img src="https://img.shields.io/badge/node-%3E%3D18-5EC8B8" alt="node >= 18">
<img src="https://img.shields.io/badge/self--hosted-%240%20to%20run-5EC8B8" alt="$0 to run">
</p>

<p align="center">
<code>backlog-engine</code> · <code>codebase-health</code> · <code>self-growing</code> · <code>parallel</code> · <code>zero-deps</code> · <code>cron-friendly</code>
</p>

---

## Why Megacycle

Most 'improve the codebase' work is reactive and forgettable. Megacycle makes it a standing loop. A cycle is one self-contained improvement scanner bound to a real signal — it reads true state (are there tests? is the README stale? are deps behind?) and proposes concrete future builds ranked by leverage. A super-loop runs the whole fleet in a bounded parallel pool, merges every prediction into a backlog keyed by build, and bumps a seen-count on repeats. When a prediction recurs past a threshold, it's minted into a new dynamic cycle — the registry literally grows itself toward the work that keeps mattering. It's cheap and offline by default (file reads only); wire in an LLM enricher and it proposes builds you didn't think of. Point it at any repo and let it compound.

---

## What it does

| Module | What it does | Signal |
|---|---|---|
| **cycle registry** | Each cycle = { scan(ctx)→{metrics,health}, predict(ctx,scan)→builds } bound to a real signal | cheap, local, $0 |
| **super-loop** | Runs the fleet in a bounded parallel pool, merges predictions into a ranked backlog | parallel + deduped |
| **self-growth** | A prediction seen N+ times is promoted into a new standing cycle — the registry grows itself | compounding |

---

## Architecture

```mermaid
flowchart LR
    R["registry\n(your cycles)"] --> P["parallel pool\nscan()"]
    P --> M["metrics + health"]
    P --> PR["predict()\nfuture builds"]
    PR --> BL[("backlog\ndedup + seen++")]
    BL --> RK["rank by\nleverage × confidence × seen"]
    BL --> PROM{"seen ≥ threshold?"}
    PROM -->|yes| NEW["mint dynamic cycle"]
    NEW -.->|grows| R
    classDef acc fill:#173d38,stroke:#5EC8B8,color:#fff;
    class PROM acc;
    class BL acc;
```

---

## Quickstart

```bash
# 1. no install needed — pure Node builtins
node lib/megacycle.cjs --dir=.                 # one round against the current project ($0, local)

# 2. compound over several rounds (backlog + registry may grow)
node lib/megacycle.cjs --dir=. --rounds=3

# 3. see the ranked backlog it built
node examples/demo.cjs

# 4. run forever on an interval (great as a cron / service)
node lib/megacycle.cjs --dir=. --loop --interval=900
```

> State (backlog + minted dynamic cycles) persists to ./data as JSONL/JSON, gitignored and auto-created. Scans are local file reads — $0 and offline. Pass your own cycles to runRound(), or an `enrich` function to have any LLM propose extra builds. Every stage is fail-open: a broken cycle degrades, the round never crashes.

---

## See it run

<p align="center">
  <img src="assets/product.svg" alt="Megacycle — product shot" width="100%">
</p>

---

## Repository layout

```
megacycle/
├── lib/
│   ├── megacycle.cjs         ← the super-loop: parallel scan → predict → backlog → promote
│   └── cycles.cjs          ← generic example cycles (tests / docs / deps / TODO-debt / untested files)
├── examples/
│   └── demo.cjs            ← run a round against this repo, print the ranked backlog
└── data/                   ← backlog.jsonl + dynamic-registry.json (gitignored, auto-created)
```

---

## Concepts

| Concept | Meaning |
|---|---|
| **Cycle** | One health scanner bound to a real signal: scan(ctx) → { metrics, health } plus predict(ctx, scan) → suggested builds. |
| **Super-loop** | Runs the whole cycle fleet in a bounded parallel pool each round and merges predictions into one ranked backlog. |
| **Backlog** | Deduplicated suggested work, ranked by leverage × confidence × how often it keeps being predicted (seen). |
| **Promotion** | A prediction seen N+ times stops being a suggestion and becomes a new standing cycle — the registry grows itself. |
| **Dynamic cycle** | A promoted cycle minted at runtime; next round it scans like any built-in. |
| **Context probes** | Cheap fs probes (files / grep / exists / ageHours) every scanner shares, so cycles stay one-screen small. |

---

## Design principles

1. **Cheap and local by default.** Scans are file reads — $0, offline, safe to run on every commit or on a timer. Heavy/LLM work is opt-in.
2. **Build ahead of need.** Cycles don't just report health; they predict the concrete builds that raise it, ranked by leverage.
3. **The checklist grows itself.** Recurring predictions are promoted into new standing cycles — the registry compounds toward what matters.
4. **Fail-open + model-agnostic.** A broken cycle degrades, never crashes the round; the optional LLM enricher is a one-function hook.

---

<p align="center"><sub>Megacycle · scan · predict · promote · MIT</sub></p>
