# AI Coding Workflow

Inspired by **Matt Pocock's** skills -- AI Engineering/ Coding??? lol. Runs on **OpenCode Go** with [`mattpocock/skills`](https://github.com/mattpocock/skills).

**Contents:** [Setup](#setup) · [Agents](#agents) · [The main pipeline](#the-main-pipeline) · [Alternate paths](#alternate-paths) · [skills.md](skills.md) · [models.md](models.md) · [LEARNING.md](LEARNING.md)

---

## Setup

Run `/setup-matt-pocock-skills` once per repo: pick a tracker (GitHub / GitLab / local `.scratch/`), triage labels, domain docs. It writes `docs/agents/*.md` plus an `## Agent skills` block in AGENTS.md / CLAUDE.md.
- Create the 7 triage labels once per tracker (`gh label create bug enhancement needs-triage needs-info ready-for-agent ready-for-human wontfix`) — setup writes the mapping, not the labels (#616)

## Agents

Every stage runs on the **build** agent. Mid-stage: flip to `plan` to discuss what you want, back to `build` to execute.

---

## The main pipeline

```
idea → planning → implementation ↔ review/fix → next step → final QA
```

```mermaid
graph LR
    ID[Idea] --> GR[ /grilling]
    GR --> SP[ /to-spec]
    SP --> TK[ /to-tickets]
    GR -->|"fits one window"| IM[ /implement · DeepSeek V4.1 Flash]
    TK -->|"multi-session"| IM
    IM --> CP{Commit useful checkpoint?}
    CP -->|No: keep implementing| IM
    CP -->|Yes| CR[ /code-review · GPT-6 Luna]
    CR --> FIND{Findings?}
    FIND -->|Yes| FIX[ /implement fixes]
    FIX --> CR
    FIND -->|No: review is green| NEXT{More steps or tickets?}
    NEXT -->|Yes| IM
    NEXT -->|No| QA[Final whole-project QA]
    QA --> DN[Done]

    EXT[/External issue or PR/] --> TR[ /triage]
    TR -->|agent brief| IM

    classDef red fill:#ff8787,color:#000
    classDef purple fill:#9775fa,color:#000
    classDef green fill:#69db7c,color:#000
    classDef blue fill:#4dabf7,color:#000
    classDef orange fill:#ffa94d,color:#000
    classDef teal fill:#63e6be,color:#000

    class ID red
    class GR,SP purple
    class TK,TR blue
    class IM,FIX orange
    class CR teal
    class QA,DN green
```

A fuzzy idea gets planned, then built in steps. Commit at useful checkpoints; review each commit, fix findings, and repeat until the review is green before moving to the next step. Once all steps are done, run final QA across the complete change. How far down the planning chain it goes depends on size — see below. Work that arrives from outside — bug reports, feature requests, unannounced PRs — enters through the triage lane (see [skills.md](skills.md)): verified, briefed, then dropped into the same implementation queue.

### Pick by build size

One question picks the depth: **can the build fit in one fresh context window?**

| Build | Flow | Example |
|---|---|---|
| tiny — could've just done it | grill → implement (same window) | add a flag, accept single-digit hours |
| small — decisions worth keeping | grill → to-spec → implement (fresh session, reads spec) | a name-matching rule worth recording |
| multi-session / parallel slices | full chain, `/implement` per ticket | fete POS: skeleton → cash sale → tenders → EOD |

- grill → to-spec → to-tickets stay in one unbroken window; every `/implement` starts fresh
- too-low tell: implement keeps blowing its window · too-high tell: the spec has one obvious ticket

---

## Alternate paths

| Path | Flow |
|------|------|
| New project | full pipeline |
| Small feature | grill → spec → implement (build fits one window — [pick by build size](#pick-by-build-size)) |
| Feature add | pick depth by [build size](#pick-by-build-size); cross-cutting: implement at max effort, then switch to GPT-6 Luna if DeepSeek repeatedly misses acceptance criteria |
| Bug fix | diagnosing-bugs → plan → implement/review/fix loop → final QA |
| Arch redesign | scan → spec → tickets → implement/review/fix loop → final QA |
| Prototype | prototype → iterate |

---

Every skill — stages, supporting skills, triage, wayfinder — lives in [skills.md](skills.md), with per-skill Default/Escalation routing lines. Model pricing, request limits, and budget tracking are in [models.md](models.md). Workflow decisions over time: [LEARNING.md](LEARNING.md).
