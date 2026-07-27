# CRAFT — my engineering framework

*The same route on every project I ship — payment systems, SaaS platforms,
client builds. The framework is the constant. The project is the variable.*

---

## 1 · CRAFT — the five phases

```mermaid
flowchart LR
    C["📋 C — CONTRACT<br/>client's words →<br/>testable acceptance criteria"]
    R["🧠 R — ROUTE<br/>architecture & plan<br/>before any code"]
    A["⚡ A — ASSEMBLE<br/>TDD build with the AI fleet<br/>red → green, small diffs"]
    F["🛡️ F — FORTIFY<br/>e2e + CI quality gates<br/>red never ships"]
    T["🚀 T — TRANSMIT<br/>deploy + verify on<br/>production, in a real browser"]
    C --> R --> A --> F --> T
    T -.->|"anything caught"| A
```

## 2 · The toolchain

```mermaid
flowchart TB
    subgraph COCKPIT["🎛️ My cockpit"]
        TMUX["tmux — one pane per agent"]
        CC["Claude Code<br/><i>CLAUDE.md · plan mode · subagents<br/>hooks · /model · permission gates</i>"]
    end
    subgraph BUILD["🔨 Build & quality"]
        STACK["App framework +<br/>strict types + design system"]
        UNIT["Unit test runner"]
        PW["Playwright — e2e +<br/>computer-use verification"]
    end
    subgraph SHIP["🚀 Ship"]
        GH["GitHub — repo + Actions CI"]
        VC["Vercel / cloud — CD"]
    end
    CC --> STACK
    CC --> UNIT
    CC -->|"MCP / driver"| PW
    STACK --> GH --> VC
    UNIT --> GH
    PW --> GH
    PW -.->|"verifies"| VC
```

**Claude Code features I drive, by name:** `CLAUDE.md` project memory (rules
read automatically every session — prepaid context, cache-friendly) · **plan
mode** (architect proposes, writes nothing) · **subagents** (parallel workers,
isolated context) · **hooks** (unit suite runs before any commit is accepted) ·
**permission gates** (deploys and deletes always ask me) · **`/model`** (tier
switching mid-session) · **headless mode** `claude -p` (scriptable one-shot
workers for mechanical tasks).

## 3 · Phase C — Contract

Every line of the client's brief becomes a **testable sentence**. If I can't
write a test for it, I ask the client until I can. Vague goals never enter
the codebase — and half of the "requirements" usually turn out to be
architecture decisions in disguise.

## 4 · Phase R — Route: my standard architecture

```mermaid
flowchart TB
    subgraph APP["Standard shape — every project"]
        UI["🖥️ UI LAYER<br/>server-rendered, thin client islands<br/><i>fast by default</i>"]
        API["🔌 API CONTRACT<br/>typed, validated at the boundary<br/><i>bad input dies here, not deeper</i>"]
        CORE["💎 DOMAIN CORE<br/>pure functions, deterministic<br/>100% unit-tested<br/><b>← the money path</b>"]
        ADAPT["🔄 ADAPTERS<br/>every external service behind an interface<br/>swappable: mock | sandbox | production"]
        INFRA["⚙️ INFRA<br/>CI · CD · browser verification"]
    end
    UI --> API --> CORE --> ADAPT
    INFRA -.->|guards| UI & API & CORE & ADAPT
```

I learned this shape building payment systems: the core logic stays pure and
heavily tested, while external providers — payment gateways, LLMs, shipping
APIs — live behind adapters. Swap the adapter, keep the core: that's how a
free demo mode, a sandbox environment, and production all run the same code.

**Generic request flow:**

```mermaid
sequenceDiagram
    actor U as User
    participant UI as UI layer
    participant API as API contract
    participant CORE as Domain core (pure)
    participant AD as Adapter (mock | real)
    U->>UI: input
    UI->>API: typed request
    API->>API: validate — garbage dies at the boundary
    API->>CORE: clean input
    CORE->>AD: external need
    AD-->>CORE: response (mode-dependent)
    CORE-->>API: typed result
    API-->>UI: response
    UI-->>U: outcome
```

## 5 · Phase A — Assemble: the agent fleet

```mermaid
flowchart TB
    ME["👨‍💻 ME — TECH LEAD<br/>spec · every diff review · every merge<br/><i>judgment is never delegated</i>"]
    ME --> ARCHI["🧠 ARCHITECT<br/><b>top model · plan mode</b><br/>reads spec + CLAUDE.md<br/>proposes design, writes nothing"]
    ME --> B1["⚡ BUILDER A<br/><b>strong model</b><br/>domain core + unit tests<br/>tools: edit, test runner"]
    ME --> B2["⚡ BUILDER B<br/><b>strong model</b><br/>UI + design system<br/>tools: edit, browser preview"]
    ME --> W["🔧 WORKER<br/><b>cheap fast model, headless -p</b><br/>boilerplate · configs · docs<br/><i>premium tokens here = waste</i>"]
    ME --> QA["🧪 QA AGENT<br/>subagent · runs suites<br/>reports failures verbatim<br/>tools: bash, playwright"]
    ME --> REV["🔍 REVIEWER<br/>fresh context, zero author bias<br/>reads the diff cold"]
    B1 -.->|diff| ME
    B2 -.->|diff| ME
    W -.->|diff| ME
    QA -.->|red / green| ME
    REV -.->|findings| ME
```

**Mission sheets — every agent gets scope, tools, and a gate:**

| Agent | Model tier | Mission | Allowed tools | Delivers | Gate before merge |
|---|---|---|---|---|---|
| Architect | Top reasoning · plan mode | Data model, module design, risk list | read-only | A plan I can veto | My approval |
| Builder A | Strong | Domain core, TDD red→green | edit + test runner | Passing unit suite | Diff review by me |
| Builder B | Strong | UI, tokens, states | edit + preview | Screens matching the system | Diff review + visual check |
| Worker | Cheap/fast · headless | Scaffolds, configs, docs | edit (scoped paths) | Mechanical diffs | Quick scan by me |
| QA | Default · subagent | Run unit + e2e, report verbatim | bash + playwright | Red/green truth | — (it *is* the gate) |
| Reviewer | Strong · fresh session | Cold-read the final diff | read-only | Findings list | Findings resolved |

**Parallel execution — the fleet runs simultaneously:**

```mermaid
gantt
    dateFormat HH:mm
    axisFormat %H:%M
    section Me (tech lead)
    Spec + CLAUDE.md           :a1, 00:00, 10m
    Review architect plan      :a2, 00:15, 5m
    Diff reviews + merges      :a3, 00:35, 25m
    Final review + ship call   :a4, 01:10, 10m
    section Architect
    Plan (plan mode)           :b1, 00:10, 10m
    section Builder A
    Tests red → core green     :c1, 00:20, 30m
    section Builder B
    UI + design system         :d1, 00:20, 35m
    section Worker (headless)
    Scaffold + configs + CI yml:e1, 00:10, 15m
    section QA
    Unit + e2e sweeps          :f1, 00:50, 20m
    section Pipeline
    CI green → deploy → verify :g1, 01:10, 15m
```

**The TDD loop — non-negotiable for the core:**

```mermaid
flowchart LR
    AC["acceptance<br/>criterion"] --> TW["AI writes<br/>the test"]
    TW --> RED["🔴 run — FAILS<br/><i>proves the test tests</i>"]
    RED --> IMPL["AI implements<br/>smallest increment"]
    IMPL --> REV["I read the diff<br/>🎯 catch & correct"]
    REV --> GRN["🟢 run — passes"]
    GRN --> CMT["commit:<br/>one concern, clear message"]
    CMT --> AC
```

## 6 · Phases F + T — the gauntlet every commit walks

```mermaid
stateDiagram-v2
    [*] --> Committed: hook runs unit suite first
    Committed --> CI: git push
    CI --> Failed: any red (lint · types · unit · e2e)
    Failed --> Committed: fix — never ships
    CI --> Deployed: all green → auto-deploy
    Deployed --> Verifying: 🖥️ computer use — AI opens a real browser on PROD
    Verifying --> Failed: visual/functional bug caught
    Verifying --> Done: brief asserted, screenshots archived
    Done --> [*]
```

"Works on my machine" is not a deliverable. A **browser-verified production
URL** is.

## 7 · Token economics — cost is an engineering dimension

| Spend | Where | Why |
|---|---|---|
| 🔴 Premium | Architecture, planning, review | Plan errors compound — the expensive mistakes live here |
| 🟡 Standard | Feature code, tests | Needs judgment, bounded blast radius |
| 🟢 Minimal | Boilerplate, configs, docs, lint | Mechanical — premium tokens here are pure waste |
| ⚪ Free | `CLAUDE.md` re-reads | Written once, cached — prepaid context |

## 8 · What the framework trains for

```mermaid
mindmap
  root((CRAFT))
    Engineering
      System design
      API contract design
      Adapter architecture
      Strict typing
    Quality
      TDD red→green
      e2e automation
      CI gates
      Computer-use verification
    AI leadership
      Agent fleet orchestration
      Model-tier economics
      Plan-mode governance
      Diff-review discipline
    Product
      Spec-first contracts
      Cost-aware modes
      Mobile-first systems
      Ship-today bias
```

## 9 · Definition of done — universal

- [ ] Every brief requirement maps to a passing test
- [ ] Core logic: 100% deterministic and unit-tested
- [ ] CI green on the shipped commit — no exceptions ever granted
- [ ] Live URL, verified by an automated browser session on production
- [ ] The git history reads as a story a reviewer can follow
- [ ] The client can check their own brief, line by line, against reality

---

*The framework is the constant. The project is the variable.*
