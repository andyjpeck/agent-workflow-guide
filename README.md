# Engineering Reliable AI Agent Workflows

This guide breaks down how Andy runs AI coding agents day to day in `andyjpeck/agent-workflows`. It is written so another software engineer can read the design, understand why each guardrail exists, and copy whatever pieces fit their own setup without adopting the whole system at once.

> **How to Read This Guide**
>
> - **Platform context**: The concrete examples come from **Antigravity** (Google's AI coding environment, also referred to internally as **Jetski**). Every core pattern works in any coding agent that supports custom instructions and subagents, including Claude Code, Cursor, and Codex.
> - **Section rhythm**: Each major section starts with the portable engineering pattern and why it matters, shows a diagram where helpful, walks through Andy's concrete implementation, and ends with what you can copy directly.
> - **What to skim**: If you write software and want the biggest gains first, focus on Sections 1 through 5, Section 7, and Section 10. Section 6 includes non-code domain profiles (UI generation, image assets, video production, and config authoring) as optional examples of how the same workflow spine adapts to other mediums.
> - **Standalone edition**: Every concept, diagram, persona definition, and starter template here stands on its own. File paths (such as `rules/global-workflow.md` or `references/personas/skeptic.md`) show how the source repository is organized if you want to mirror the layout.

## Table of Contents

1. [What to Steal First](#1-what-to-steal-first)
2. [Progressive-Disclosure Context Architecture](#2-progressive-disclosure-context-architecture)
3. [Core 8-Phase Creation Workflow and Right-Sizing](#3-core-8-phase-creation-workflow-and-right-sizing)
4. [Human-in-the-Loop Controls: Gates, Grill-Me, and Prototyping](#4-human-in-the-loop-controls-gates-grill-me-and-prototyping)
5. [Stateless Persona Review Engine and Persona Definitions](#5-stateless-persona-review-engine-and-persona-definitions)
6. [Domain Profiles (Pluggable Specializations)](#6-domain-profiles-pluggable-specializations)
7. [Safe Autonomous Git Branching and Merged Delivery](#7-safe-autonomous-git-branching-and-merged-delivery)
8. [Observability: State Machine, Progress Tracking, and Dashboard](#8-observability-state-machine-progress-tracking-and-dashboard)
9. [Companion Policies and Config Hygiene](#9-companion-policies-and-config-hygiene)
10. [Adoption Playbook and Starter Templates](#10-adoption-playbook-and-starter-templates)

---

## 1. What to Steal First

Unstructured agent sessions tend to fail in predictable ways. The agent starts coding before requirements are clear, dumps a wall of five questions at once, agrees with its own broken plan during self-review, bloats its context window with a massive instruction file, or commits straight to `main`.

You don't need to copy an entire repository to fix those failures. Pick the pain point that hits you most often and grab that specific pattern.

| Common Agent Failure Mode | Pattern That Fixes It | Read the Pattern | Copyable Starter |
| :--- | :--- | :--- | :--- |
| Jumps into code before requirements are clear | Right-sizing + ask-first alignment | [Section 3](#3-core-8-phase-creation-workflow-and-right-sizing) | [Template 1](#template-1-always-on-workflow-rule) |
| Asks 6 bundled questions in one wall of text | Single-decision Questioning Protocol + Grill-Me | [Section 4](#4-human-in-the-loop-controls-gates-grill-me-and-prototyping) | [Template 2](#template-2-grill-me-single-decision-alignment-prompt) |
| Rubber-stamps its own bugs and blind spots | Fresh read-only stateless persona subagents | [Section 5](#5-stateless-persona-review-engine-and-persona-definitions) | [Template 3](#template-3-stateless-reviewer-subagent-prompt) |
| Re-litigates decisions you already settled | `aligned-decisions.md` anti-relitigation log | [Section 5](#5-stateless-persona-review-engine-and-persona-definitions) | [Template 4](#template-4-aligned-decisions-log) |
| Instruction file grows huge and agent ignores half of it | 4-tier progressive disclosure + hard file budgets | [Section 2](#2-progressive-disclosure-context-architecture) | [Template 1](#template-1-always-on-workflow-rule) |
| Commits to `main`, force-pushes, or leaves messy branches | Pre-edit feature branch + fail-closed PR merge | [Section 7](#7-safe-autonomous-git-branching-and-merged-delivery) | [Template 1](#template-1-always-on-workflow-rule) (rule 5) + `git-branch.md` |
| Long multi-step runs turn into a black box | Single `state.yaml` rendered to checklist + HUD | [Section 8](#8-observability-state-machine-progress-tracking-and-dashboard) | `state.yaml` |
| Generated docs and emails sound obviously AI-written | Two-layer human-writing filter + fact check | [Section 9](#9-companion-policies-and-config-hygiene) | `rules/human-writing.md` |

If you only steal three habits this week, steal these in order:

1. **One decision at a time** ([Section 4](#4-human-in-the-loop-controls-gates-grill-me-and-prototyping)) to stop messy back-and-forth during design.
2. **Fresh read-only persona subagents** ([Section 5](#5-stateless-persona-review-engine-and-persona-definitions)) so the agent stops grading its own homework.
3. **Feature-branch isolation before the first edit** ([Section 7](#7-safe-autonomous-git-branching-and-merged-delivery)) so bad runs stay cheap to throw away.

---

## 2. Progressive-Disclosure Context Architecture

### Pattern and Why It Matters

Most engineers start by writing one giant global instruction file (`CLAUDE.md`, `.cursorrules`, or `GEMINI.md`) containing every coding convention, git rule, review checklist, and writing tip they care about. Once that file crosses a few thousand words, two things happen: every single turn pays that token tax even for a trivial question, and the model starts dropping rules buried in the middle.

The fix is **progressive disclosure**. Split your instructions into layers based on how often they are needed, enforce strict size budgets on each layer, and load deeper procedures only when the active task calls for them:

1. **Tier 1 (Always-On Rules)**: Short, high-signal policies loaded every turn. They state hard invariants (like "never commit to `main`") and route the agent to the right skill when a trigger condition matches.
2. **Tier 2 (Skill Routers)**: Compact table-of-contents playbooks loaded only when a workflow activates. They define the lifecycle, decision tables, and links to deeper files without spelling out every step inline.
3. **Tier 3 (On-Demand References)**: Individual phase docs, domain profiles, reviewer personas, and templates. The agent loads only the active phase, the active domain profile, and the specific personas needed for the current gate.
4. **Tier 4 (Script-Consumed Assets)**: Large templates (such as HTML/CSS dashboards) consumed strictly by deterministic scripts and never read into the LLM's context window.

### Architecture Diagram

```mermaid
flowchart TD
    subgraph T1["Tier 1: Always-On Rules (<= 50 L / <= 3,000 B soft; 24,000 B hard)"]
        RWF["global-workflow.md (routing & core invariants)"]
        RHW["human-writing.md (prose vs. config boundary)"]
        RCC["conversation-closing.md (archive-ready closer)"]
        RM["GEMINI.md + .agents/rules.json & .agents/skills.json"]
    end
    subgraph T2["Tier 2: Skill Routers (<= 120 L / <= 6,000 B soft)"]
        SCW["creation-workflow/SKILL.md (orchestrator)"]
        SHW["human-writing/SKILL.md (Draft / Rewrite / Audit)"]
    end
    subgraph T3["Tier 3: On-Demand References (<= 150 L / <= 7,500 B soft)"]
        Phases["phases/ (01..08, grill-me, prototyping, review, progress, git)"]
        Profiles["profiles/ (code, stitch-ui, image, video, jetski-config)"]
        Personas["personas/ (9 stateless reviewers, loaded per gate)"]
        Templates["templates/ (read only on scaffold)"]
        HWRefs["human-writing/references/ (patterns, voice, channels)"]
    end
    subgraph T4["Tier 4: Script-Consumed Assets (never read by LLM)"]
        Dash["assets/dashboard-template.html via render-progress.py"]
    end

    RWF --> SCW
    RHW --> SHW
    RM --> SCW
    SCW --> Phases
    SCW --> Profiles
    SCW --> Personas
    SCW --> Templates
    SHW --> HWRefs
    Phases --> Dash
```

### Concrete Reference Implementation (Antigravity)

The 3 workflow and writing rules and 2 core skills covered in this guide live in a single version-controlled repository (`andyjpeck/agent-workflows`). Every tier carries a strict size cap enforced by CI/local linting (covered in [Section 9](#9-companion-policies-and-config-hygiene)):

| Layer | Paths Covered Here | Soft Line Cap | Soft Byte Cap | Platform Hard Cap |
| :--- | :--- | :---: | :---: | :---: |
| Tier 1 Rules | `GEMINI.md`, `rules/*.md`, `.agents/rules/*.md` | `<= 50` lines | `<= 3,000` B | `<= 24,000` B (Antigravity non-bypassable cap post-include) |
| Tier 2 Skill Routers | `skills/creation-workflow/SKILL.md`, `skills/human-writing/SKILL.md` | `<= 120` lines | `<= 6,000` B | None |
| Tier 3 References | `skills/*/references/**/*.md` | `<= 150` lines | `<= 7,500` B | None |
| Tier 4 Assets | `skills/creation-workflow/assets/dashboard-template.html` | N/A | N/A | Never read into LLM context |

Any intentional exception to a soft cap requires an explicit `<!-- budget-exception: reason -->` comment inside the file, which keeps bloat intentional instead of accidental.

#### Discovery, Local Install, and Remote Sync

Antigravity runs across both local workstations and cloud remote sessions, and those two environments discover configs slightly differently:

- **Local workstations**: `install.sh` (`--dry-run`, `--uninstall`, `--target <dir>`, `--force`) symlinks `rules/*.md` and `skills/*` into `~/.gemini/config/`. Pulling updates in the repo keeps local rules and skills up to date automatically.
- **Cross-platform workspace manifests**: `.agents/rules.json` and `.agents/skills.json` expose the `rules` and `skills` folders when `agent-workflows` is attached to a workspace, with zero file duplication:

```json
{
  "entries": [
    { "path": "rules" }
  ]
}
```

- **Remote cloud sessions**: Local `~/.gemini/config/rules/*.md` files do not sync automatically to standalone remote chats. To keep behavior consistent everywhere, personal skills are synced remotely (so `creation-workflow` and `human-writing` stay available in every remote conversation), `human-writing/SKILL.md` mirrors its concise exclusion boundary in §1 so it remains safe even without `rules/human-writing.md`, and `GEMINI.md` includes a top-level fallback pointer reminding the agent to read the 3 always-on rules if they are not already loaded.

For how this exact 4-tier layout maps onto Claude Code (`CLAUDE.md`), Cursor (`.cursor/rules/*.mdc`), and Codex (`AGENTS.md`), see the consolidated table in [Section 10](#10-adoption-playbook-and-starter-templates).

### What to Copy

- Keep your always-on root file under 50 lines. Put only hard invariants and pointers to deeper files in it.
- Define each repeated procedure (Git branching, code review protocol, PR merging) in one file and link to it instead of pasting checklists into multiple prompts.
- Keep large static templates out of LLM context and render them through small deterministic scripts.

---

## 3. Core 8-Phase Creation Workflow and Right-Sizing

### Pattern and Why It Matters

Applying heavyweight upfront specs and multi-round reviews to a one-line bug fix wastes time. Skipping alignment and architecture review on a multi-file feature causes expensive rework. The solution is a single **8-phase spine** combined with **right-sizing at intake** (`Small`, `Medium`, or `Large`) and **mid-flight resizing** if a task turns out harder than expected.

Two intake rules make this practical in real conversations:

- **Mid-chat pivot recovery**: Real engineering chats often start as casual Q&A ("how does auth refresh work here?") and suddenly pivot into building ("cool, let's refactor it"). The workflow triggers on that pivot, absorbs everything already decided in chat without re-asking, classifies the size, and pauses if anything is still ambiguous before touching code.
- **Visible demarcation**: Whenever the workflow activates or changes phase or size, the agent emits a one-line status badge (for example, `🧭 **Creation Workflow** · Phase 2: Alignment · medium · code`) and suppresses it on steady-state turns so chat stays clean.

### End-to-End Lifecycle Flowchart

```mermaid
flowchart TD
    Intake["Intake: Absorb Context, Pick Profile & Size"]
    SAlign["Small: Inline Alignment (pause if open-ended)"]
    P1["Phase 1: Ideation (Large, or optional Medium)"]
    P2["Phase 2: Alignment & 02-spec.md"]
    Loops["Optional Loops: Grill-Me & Low-Fi Prototyping"]
    P3["Phase 3: Stateless Spec Review (Large only)"]
    P4["Phase 4: Work Plan (03-plan.md)"]
    P5["Phase 5: Stateless Plan Review (Combined Spec+Plan on Medium)"]
    P6["Phase 6: Implement (feature branch in Git repos)"]
    Resize["Mid-Flight Resize -> Log & Backfill Gates"]
    P7["Phase 7: Validate (Checks + Stateless Verifier / Critic)"]
    P8["Phase 8: Deliver (PR, Auto-Merge, Post-Merge Apply)"]
    Pause["Human Pause Gate (Ambiguity / Resize / Escalation / Spend / Blocked)"]

    Intake -->|"Small"| SAlign
    SAlign -->|"Open-ended"| Pause
    SAlign -->|"Clear or Aligned"| P6
    Intake -->|"Medium / Large"| P1
    P1 --> P2
    P1 -.->|"Fuzzy options"| Loops
    P2 -.->|"Ambiguous or unproven"| Loops
    Loops -.->|"Locked in aligned-decisions.md"| P2
    P2 -->|"Large"| P3
    P2 -->|"Medium (skips P3)"| P4
    P3 -->|"0 Blockers"| P4
    P3 -.->|"Escalate"| Pause
    P4 --> P5
    P5 -->|"0 Blockers"| P6
    P5 -.->|"Escalate"| Pause
    P6 -.->|"Scope or risk grows"| Resize
    Resize -.-> P2
    P6 -.->|"Spend gate"| Pause
    P6 --> P7
    P7 -->|"0 Blockers"| P8
    P7 -.->|"Escalate"| Pause
    P8 -.->|"Blocked / Opt-out / Irreversible"| Pause
```

### Sizing Matrix (Phase by Tier)

| Phase | Small | Medium | Large | Canonical Reference |
| :--- | :---: | :---: | :---: | :--- |
| 1. Ideation | Skip | Optional | Required | `01-ideation.md` |
| 2. Alignment / Spec | Quick inline (pause if open-ended) | Required (`02-spec.md`) | Required (`02-spec.md`) | `02-alignment.md` |
| 3. Spec Review | Skip | Skip (combined into Phase 5) | Required | `03-spec-review.md` |
| 4. Plan | Skip | Required (`03-plan.md`) | Required (`03-plan.md`) | `04-plan.md` |
| 5. Plan Review | Skip | Combined Spec + Plan Review | Required (Plan Review) | `05-plan-review.md` |
| 6. Implement | Required | Required | Required | `06-implement.md` |
| 7. Validate | Light self-check + fast checks | Required | Required | `07-validate.md` |
| 8. Deliver | Required | Required | Required | `08-deliver.md` |

Why `Medium` combines Spec Review and Plan Review at Phase 5: running two separate full review gates on a medium-sized task adds latency without much extra safety. Writing `02-spec.md` and `03-plan.md` first, then letting fresh personas pressure-test both together in one combined gate, catches requirements flaws and sequencing flaws in a single pass. If a reviewer uncovers a fundamental spec flaw that invalidates the whole plan, the workflow pauses and upgrades `Medium` to `Large`, marking open items deferred and routing back to Phase 2/3.

### Phase-by-Phase Walkthrough

1. **Phase 1: Ideation** (`01-ideation.md`): Frame the opportunity, constraints, and 2 to 4 genuinely distinct approaches with strengths, risks, and unknowns. Use low-fi prototypes if prose cannot separate competing options. Auto-proceed on a clear winner, or pause if the choice is subjective.
2. **Phase 2: Alignment and Spec** (`02-alignment.md`): Lock problem, in-scope deliverables, explicit non-goals, design constraints (including target surfaces like Desktop, IDE, CLI, Web, or Mobile when runtime capabilities differ), risks, and measurable acceptance criteria. On `Small` clear tasks, write a 2 to 5 bullet inline summary and go straight to Phase 6. On open-ended `Small` tasks, pause for 2 to 3 quick alignment questions first. On `Medium` and `Large`, write `.workflow/<slug>/02-spec.md` and log every user-confirmed choice in `aligned-decisions.md`.
3. **Phase 3: Spec Review** (`03-spec-review.md`): `Large` initiatives only. Spawn fresh stateless subagents to attack `02-spec.md` for hidden assumptions, factual errors, missing edge cases, and misaligned value before investing in a detailed plan.
4. **Phase 4: Work Plan** (`04-plan.md`): Decompose `02-spec.md` into ordered milestones with explicit target files, dependencies, rollback paths, and a validation table mapping every acceptance criterion to a concrete verification method. Write `.workflow/<slug>/03-plan.md`.
5. **Phase 5: Plan Review** (`05-plan-review.md`): On `Large`, fresh personas review `03-plan.md` against `02-spec.md`. On `Medium`, fresh personas run a Combined Spec and Plan Review across both files.
6. **Phase 6: Implement** (`06-implement.md`): In Git repos, isolate work on a clean feature branch first ([Section 7](#7-safe-autonomous-git-branching-and-merged-delivery)). Execute milestones in order without absorbing unrelated refactors, running fast sanity checks after each milestone rather than waiting until the end. If hidden complexity exceeds the tier, stop and resize upward.
7. **Phase 7: Validate** (`07-validate.md`): Run all automated checks (tests, lint, typecheck, build) and interactive walkthroughs, then dispatch stateless reviewers (`verifier` plus profile reviewers and `fact-checker` on `Large` or high-fact tasks) against `02-spec.md` and `aligned-decisions.md`.
8. **Phase 8: Deliver** (`08-deliver.md`): Update pre-commit docs and ADRs, update `state.yaml`, commit cleanly on the feature branch, push, open a PR, synchronously auto-merge when checks and branch rules pass, sync local default branch, delete the merged branch, run post-merge apply steps, and summarize outcomes.

### Per-Initiative Artifact Layout

For any `Medium`, `Large`, or non-trivial `Small` task, `init-initiative.sh` creates the initial working directory (`state.yaml`, `aligned-decisions.md`, `prototypes/`, and `reviews/`), and subsequent phases populate `01-ideation.md`, `02-spec.md`, `03-plan.md`, and `reviews/*.md`:

```text
.workflow/<initiative-slug>/
├── state.yaml            # Canonical state: size, medium, phase, status, pause, timing, gates, reviews
├── aligned-decisions.md  # User-confirmed choices and explicit waivers (reviewers must respect)
├── 01-ideation.md        # Optional ideation notes and option comparisons
├── 02-spec.md            # Problem, scope, non-goals, constraints, measurable acceptance criteria
├── 03-plan.md            # Ordered milestones, AC-to-verification mapping, risks and rollback
├── prototypes/           # Throwaway low-fidelity spikes, mocks, or Stitch downloads
└── reviews/              # Logged rounds: spec-r1.md, plan-r1.md, validate-r1.md
```

### What a Real Run Looks Like

Here is how a typical `Medium` feature request plays out from first prompt to merged PR:

1. **Prompt**: You ask: *"Add CSV export to the usage dashboard."*
2. **Intake and Alignment (2 quick turns)**: The agent activates `creation-workflow` (`medium`, `code`), inspects the repo's existing table component and data model on its own, and pauses with one focused question at a time (for example, client-side Blob download vs. server endpoint, then raw rows vs. filtered view). You answer in two clicks.
3. **Spec and Plan (hands-off)**: The agent scaffolds `.workflow/csv-export/`, logs your two choices in `aligned-decisions.md`, writes `02-spec.md` and `03-plan.md`, and updates the progress dashboard. No interruption.
4. **Combined Spec and Plan Review (hands-off)**: Fresh read-only subagents (`skeptic`, `architect`, `fact-checker`, `user-advocate`) audit both docs. `skeptic` flags CSV formula injection (`=`, `+`, `-`, `@` cell prefixes) as a `Blocker`. The agent adds CSV escaping to the spec and plan, runs a cheap diff-only Round 2 delta check, passes with 0 Blockers, and moves on automatically.
5. **Implement (hands-off)**: The agent creates `feat/csv-export` from fresh `origin/main`, implements the exporter and unit tests (including formula-injection cases), and runs the test suite after each milestone.
6. **Validate (hands-off)**: All automated tests pass. Fresh `code-reviewer` and `verifier` subagents audit the diff and verify every acceptance criterion against `02-spec.md`. 0 Blockers.
7. **Deliver (hands-off)**: The agent commits on `feat/csv-export`, pushes, opens a PR, waits for CI checks to pass, merges into `main`, deletes the branch, fast-forwards local `main`, and hands you the final summary.

Total human interruptions for the entire feature: **2 clicks during alignment**, and zero babysitting through review, testing, and PR merge.

### What to Copy

- Adopt the 3-tier sizing rule (`Small` = inline alignment -> build, `Medium` = spec + plan + combined review -> build -> validate, `Large` = full 8 phases).
- Put all temporary workflow artifacts under a predictable `.workflow/<slug>/` folder so they never mix with application source files.
- Always require a Validation Mapping table in your plan linking every acceptance criterion to a concrete test or check.

---

## 4. Human-in-the-Loop Controls: Gates, Grill-Me, and Prototyping

### Pattern and Why It Matters

Two opposite failure modes ruin agent ergonomics: an agent that asks permission before every minor file edit, and an agent that silently guesses on major architectural tradeoffs or destructive actions.

This workflow stays **hands-off by default**. Once a phase is clean, the agent auto-proceeds to the next phase and pauses **only** on four explicit conditions:

1. **Ambiguity or close tradeoffs**: Unclear requirements, subjective product or visual choices, or open-ended requests (even on `Small` tasks, unless you explicitly delegate with something like "pick defaults").
2. **Mid-flight resize**: Scope, risk, or complexity exceeds the current tier (`Small -> Medium` or `Medium -> Large`).
3. **Review escalation**: An unresolved `Blocker` after max auto-review rounds, a waiver request, or conflicting `Blocker`s between two personas.
4. **Irreversible, blocked, or costly external actions**: Blocked Git merges, user merge opt-outs, direct pushes to the default branch (`main`/`master`), force-pushes, branch-protection bypasses (`--admin`), publishing/deploying/deleting, or profile Spend Gates before paid media APIs.

### The Questioning Protocol

Whenever the agent needs human input during alignment or ideation, `02-alignment.md` enforces three strict UX rules:

- **One single decision per turn**: Never batch three unrelated questions into one reply or bundle two axes (like naming plus architecture) into compound options.
- **One brief context block only**: Put a single short context paragraph right above the decision. Do not stack multiple context blocks or recap every previous answer.
- **Structured selection**: Present concrete options with `(Recommended)` on the recommended choice (using interactive selection UI like `ask_question` when available, or terse inline options in plain CLI chat).

### Grill-Me Frontier Interviews and Low-Fi Prototyping

For underspecified `Medium` or `Large` work, `grill-me.md` runs a structured design-tree interview, paired with `prototyping.md` whenever prose cannot resolve a technical or UX unknown.

```mermaid
flowchart TD
    Start["Underspecified Medium / Large Request"]
    Seed["Seed Design Tree from Chat + Existing Decisions"]
    Fact["Fact-Find First: Inspect Codebase / Env"]
    Prune["Auto-Resolve Low-Risk Defaults (keep out of aligned-decisions.md)"]
    Frontier{"Open High-Leverage Frontier Node?"}
    CanProse{"Can Prose Settle This Branch?"}
    Proto["Build Throwaway Spike in .workflow/{slug}/prototypes/"]
    ObjWin{"Objective Winner?"}
    AutoRes["Record Findings in Spec/Ideation & Recompute Tree"]
    Ask["Ask 1 Root-First Decision (1 Context Block + Options)"]
    Sync["Log Confirmed Choice in aligned-decisions.md & Recompute Tree"]
    Escape{"User Delegated Remaining Choices?"}
    ApplyDef["Log Delegation, Apply Defaults"]
    Draft["Write 01-ideation.md or 02-spec.md"]

    Start --> Seed --> Fact --> Prune --> Frontier
    Frontier -->|"No"| Draft
    Frontier -->|"Yes"| CanProse
    CanProse -->|"No"| Proto --> ObjWin
    ObjWin -->|"Yes"| AutoRes --> Frontier
    ObjWin -->|"No (subjective)"| Ask
    CanProse -->|"Yes"| Ask
    Ask --> Escape
    Escape -->|"Yes"| ApplyDef --> Draft
    Escape -->|"No"| Sync --> Frontier
```

Key mechanics that make Grill-Me fast instead of tedious:

- **Fact-find first**: Inspect the codebase, config files, and environment before asking. Never ask the user something you can look up in two seconds.
- **Work root-first**: Order open decisions as a tree and ask the root question that prunes the largest downstream subtree first.
- **Do not lock unconfirmed defaults**: Obvious low-risk defaults go into `02-spec.md`, **not** `aligned-decisions.md`. That way stateless reviewers in Phase 3/5 can still challenge the agent's assumptions while leaving user-confirmed choices alone.
- **Prototype uncertain branches**: Build minimal throwaway spikes (code snippets, static HTML mocks, sample prompts, wireframes) under `.workflow/<slug>/prototypes/<option>/` comparing options at matching fidelity against 2 to 4 explicit criteria. Auto-proceed if one option wins objectively, or pause if tradeoffs stay subjective.
- **Clean escape hatch**: If the user says "pick defaults" or "just run with your recommendations," log the delegation in `aligned-decisions.md`, apply recommended defaults, and exit the interview immediately.

### What to Copy

- Add the "one single decision per turn, one brief context block, inspect the codebase before asking" rule to your agent instructions today. It improves alignment sessions immediately.
- Separate **user-confirmed decisions** (`aligned-decisions.md`) from **agent-assumed defaults** (`02-spec.md`) so reviewers know which choices are negotiable.

---

## 5. Stateless Persona Review Engine and Persona Definitions

### Pattern and Why It Matters

Asking the same agent conversation to "review your own code carefully" rarely catches deep bugs. The model shares the same blind spots, rationalizations, and sunk-cost bias that produced the artifact in the first place, and its context window is already full of implementation chatter.

This workflow replaces self-review with **fresh, read-only stateless persona subagents** defined in `review-protocol.md`:

1. **Zero conversational bias**: Every review gate spawns brand-new read-only subagents carrying zero prior conversation history. Each subagent receives only its persona file, `aligned-decisions.md`, and the scoped artifact(s) under review.
2. **Anti-relitigation contract**: Every reviewer is explicitly told to respect `aligned-decisions.md` and never re-litigate user-confirmed choices or waivers unless they contradict a newly discovered hard constraint.
3. **Token-efficient delta re-reviews**: Round 1 sends the full artifact. If Round 1 finds `Blocker`s, the orchestrator fixes them and spawns fresh Round 2+ reviewers with **only** `aligned-decisions.md`, the open `Blocker`/`Major` findings from Round `N-1`, and the exact diff since Round `N-1` (instructed to verify prior fixes and flag only new regressions).
4. **Severity rubric and round caps**:
   - **Blocker**: Must fix before advancing (broken invariant, factual/security/correctness flaw, missing core requirement, unjustified budget breach).
   - **Major**: Material quality improvement. Fix if straightforward or log a deferral rationale.
   - **Minor**: Polish or cleanup. Fix opportunistically, never blocks.
   - **Pass**: `0` unresolved `Blocker`s auto-proceeds to the next phase.
   - **Cap and Escalation**: Auto-loops cap at 3 rounds (2 rounds on `Medium` if converging). Any `Blocker` remaining at the cap, any waiver request, or conflicting `Blocker`s across two personas pauses for human decision. Human waivers get logged in `aligned-decisions.md`.

### Stateless and Delta Review Sequence Diagram

```mermaid
sequenceDiagram
    participant Orch as Orchestrator
    participant R1 as Fresh Subagents Round 1
    participant R2 as Fresh Subagents Round 2 Plus
    participant Human as Human Escalation

    Orch->>R1: Persona + aligned-decisions.md + Full artifact
    R1-->>Orch: Findings (Blocker, Major, Minor)
    alt 0 Blockers
        Orch->>Orch: Log review, update state.yaml, auto-proceed
    else Blockers found
        Orch->>Orch: Revise artifact and log Round 1
        loop Up to max 2 or 3 rounds
            Orch->>R2: Persona + aligned-decisions.md + Open findings + Diff only
            R2-->>Orch: Verify fixes and flag new regressions
            alt 0 Blockers
                Orch->>Orch: Log pass and auto-proceed
            else Blockers remain below cap
                Orch->>Orch: Revise artifact and log round
            else Blockers at cap or conflict
                Orch->>Human: Pause and escalate for decision or waiver
            end
        end
    end
```

### Gate-to-Persona Routing Matrix

Summoning rules live in the phase docs (`03-spec-review.md`, `05-plan-review.md`, `07-validate.md`) and active domain profiles (`references/profiles/*.md`):

| Review Gate | Medium Tier | Large Tier | Profile Additions |
| :--- | :--- | :--- | :--- |
| Phase 3: Spec Review | Skipped (combined into Phase 5) | `skeptic`, `user-advocate`, `fact-checker` | `jetski-config`: +`prompt-hygiene` · `image`: +`visual-critic` (brief) · `video`: +`video-critic` (brief/shot list) |
| Phase 5: Plan Review (Combined on Medium) | `skeptic`, `architect`, `fact-checker` (+`user-advocate` if user-facing) | `architect`, `skeptic` (+`fact-checker` if unverified technical assumptions) | `jetski-config`: +`prompt-hygiene` · Medium only: `image`: +`visual-critic` (brief) · `video`: +`video-critic` (brief/shot list) |
| Phase 7: Validate | `verifier` + active profile reviewer (+`fact-checker` if platform, external API, or factual claims) | `verifier`, `fact-checker` + active profile reviewer(s) | `code`: +`code-reviewer` (+`visual-critic` if `stitch-ui`/`image`) · `jetski-config`: +`prompt-hygiene` · `image`: +`visual-critic` · `video`: +`video-critic` |

### Quick-Scan Persona Roster

| Persona | Scope | Core Responsibility | Canonical File |
| :--- | :--- | :--- | :--- |
| `skeptic` | General | Hidden assumptions, blind spots, edge cases, failure modes | `skeptic.md` |
| `user-advocate` | General | Clarity, ergonomics, user value, sensible defaults | `user-advocate.md` |
| `architect` | General | Modularity, simplicity, single sources of truth, sequencing | `architect.md` |
| `verifier` | General | Acceptance-criteria traceability and objective proof | `verifier.md` |
| `fact-checker` | General | Empirical verification of paths, APIs, flags, limits, and claims | `fact-checker.md` |
| `code-reviewer` | `code` | Diff audit for bugs, edge cases, security, maintainability, tests | `code-reviewer.md` |
| `prompt-hygiene` | `jetski-config` | Progressive disclosure, compaction, frontmatter, budgets, doc sync | `prompt-hygiene.md` |
| `visual-critic` | `image`, `stitch-ui` | Pre-gen briefs, raster image QA, and target-vs-rendered UI screenshots | `visual-critic.md` |
| `video-critic` | `video` | Pre-gen shot lists and rendered video/proxy, contact sheets, and audio QA | `video-critic.md` |

### Complete Persona Definitions

Every persona file is intentionally short (10 to 25 lines) so it loads fast and focuses the subagent on one narrow lens instead of turning into a vague "review everything" prompt.

#### 1. Skeptic (`skeptic.md`)
- **Role**: Adversarial thinker who hunts for hidden assumptions, blind spots, failure modes, and fragile logic.
- **Review Lens**:
  - Challenge unstated premises: what must be true for this to work, and what happens when it is not?
  - Hunt for edge cases, scope gaps, perverse incentives, and unhandled failure states.
  - Flag hand-waving ("handle appropriately", "should be fast") that hides real complexity.
- **Output Format**: Concise findings grouped as `Blocker`, `Major`, and `Minor` (each with Location, Issue, Suggested Fix).
- **When Summoned**: Phase 3 Spec Review (`Large`) and Phase 5 Plan Review (`Medium` Combined and `Large`).

#### 2. User Advocate (`user-advocate.md`)
- **Role**: End-user representative evaluating clarity, ergonomics, usefulness, and alignment with the user's real goal.
- **Review Lens**:
  - Does this solve the user's actual problem directly, without unnecessary friction or ceremony?
  - Are workflows, interfaces, copy, or outputs clear to someone using them for the first time?
  - Are pause points, error messages, and defaults sensible and respectful of user time?
- **Output Format**: Concise findings grouped as `Blocker`, `Major`, and `Minor` (each with Location, Issue, Suggested Fix).
- **When Summoned**: Phase 3 Spec Review (`Large`) and Phase 5 Combined Spec & Plan Review (`Medium`, when user-facing).

#### 3. Architect (`architect.md`)
- **Role**: Systems designer evaluating structure, modularity, feasibility, simplicity, and long-term maintainability.
- **Review Lens**:
  - Is the design cleanly decomposed with clear boundaries and single sources of truth?
  - Can anything be simplified, compacted, or deduplicated without losing capability?
  - Are dependencies, ordering, and extension points sound for future iterations?
  - Do proposed tasks and interfaces actually fit together end-to-end?
- **Output Format**: Concise findings grouped as `Blocker`, `Major`, and `Minor` (each with Location, Issue, Suggested Fix).
- **When Summoned**: Phase 5 Plan Review (`Medium` Combined and `Large`).

#### 4. Verifier (`verifier.md`)
- **Role**: Strict acceptance auditor checking completeness, traceability, and objective proof that every requirement is satisfied.
- **Review Lens**:
  - Trace every requirement and acceptance criterion in `02-spec.md` to concrete delivered artifacts and test/check evidence.
  - Flag missing deliverables, unverified criteria, broken links/paths, or silent scope drift.
  - Verify workflow state (`state.yaml`), waivers (`aligned-decisions.md`), and documentation accurately reflect what was actually built.
- **Output Format**: A brief **Criteria Matrix** (`Criterion -> Pass/Fail + evidence`) followed by findings grouped as `Blocker`, `Major`, and `Minor` (each with Location, Issue, Suggested Fix).
- **When Summoned**: Phase 7 Validate (`Medium` and `Large`, every profile).

#### 5. Fact Checker (`fact-checker.md`)
- **Role**: Empirical auditor verifying that every factual claim, technical assumption, API/CLI behavior, path, limit, and citation in the artifact is actually true.
- **Review Lens**:
  - Identify every concrete factual or technical claim (file paths, tool flags, platform limits, schemas, stats, external capabilities).
  - Verify claims against primary sources (actual files in the workspace, installed docs, command output, or authoritative references) and never accept plausible-sounding claims on faith.
  - Flag hallucinated flags/paths, outdated behavior, unverified assumptions stated as fact, and contradictions between files.
  - Distinguish verified facts from unproven hypotheses (mark unproven hypotheses that need a spike/prototype or explicit citation).
- **Output Format**: Concise findings grouped as `Blocker` (false or contradicted claim), `Major` (unverified critical assumption), and `Minor` (imprecise phrasing). Each finding requires Location, Claim (quoted), Evidence (what primary source actually shows), and Suggested Fix.
- **When Summoned**: Phase 3 Spec Review (`Large`), Phase 5 Combined Spec & Plan Review (`Medium`, or `Large` when unverified technical assumptions exist), and Phase 7 Validate (`Large`, or `Medium` when platform/external API/factual claims are present).

#### 6. Code Reviewer (`code-reviewer.md`)
- **Role**: Read-only software engineer auditing changed diffs (and relevant callers/tests) for defects, maintainability, security, and test quality. Focuses strictly on code quality and leaves spec-to-deliverable traceability to `verifier`.
- **Review Lens**:
  - **Correctness and Edge Cases**: Logic bugs, off-by-one/null/concurrency hazards, error handling, and boundary conditions.
  - **Security and Safety**: Injection, auth/permission flaws, unsafe deserialization, path traversal, and leaked secrets or debug artifacts.
  - **Maintainability**: Unnecessary complexity, dead code, leaky abstractions, or unrequested scope creep.
  - **Tests**: Missing unit/integration coverage for new behavior, brittle assertions, or untested failure paths.
- **Output Format**: Concise findings grouped as `Blocker`, `Major`, and `Minor` (each with Location, Issue, Suggested Fix).
- **When Summoned**: Phase 7 Validate (`Medium` and `Large`) under the `code` profile.

#### 7. Prompt Hygiene (`prompt-hygiene.md`)
- **Role**: Antigravity/Jetski config auditor checking progressive disclosure, compaction/deduplication, frontmatter/budgets, and doc sync.
- **Review Lens**:
  - **On-demand pattern**: Rule files (`GEMINI.md`, `AGENTS.md`, `rules/*.md`, `.agents/rules/*.md`) stay ultra-lean and delegate procedures to skills. `SKILL.md` routers link `references/` loaded strictly on demand.
  - **Compaction and deduplication**: Flag repeated instructions across rules, `SKILL.md`, phases, profiles, and personas (respecting intentional remote mirror pairs), filler prose, and generic model advice.
  - **Budgets and frontmatter**: Verify soft caps (rules `<= 50` L / `<= 3,000` B, `SKILL.md` `<= 120` L / `<= 6,000` B, `references/**/*.md` `<= 150` L / `<= 7,500` B unless justified via `<!-- budget-exception: reason -->`), non-bypassable `24,000` B rule platform cap, valid `SKILL.md` frontmatter (`name` + third-person `description`), and required `trigger` frontmatter on `rules/*.md` and `.agents/rules/*.md`.
  - **Doc sync**: Verify `README.md` and `docs/architecture.md` accurately reflect every rule, `.agents/*.json` manifest, skill, phase, persona, profile, template, asset, and script.
- **Output Format**: Concise findings grouped as `Blocker`, `Major`, and `Minor` (Location, Issue, Suggested Fix).
- **When Summoned**: Phase 3 Spec Review, Phase 5 Plan Review, and Phase 7 Validate under the `jetski-config` profile.

#### 8. Visual Critic (`visual-critic.md`)
- **Role**: Read-only visual auditor reviewing pre-generation visual briefs in `02-spec.md` and post-generation rasters via `view_file` (omitting line ranges so images load as binaries). Focuses on visual craft and fidelity, leaving checklist traceability to `verifier`. If raster viewing is unavailable, reports a `Blocker` inspection gap rather than guessing.
- **Review Lens**:
  - **Brief fidelity**: Subject, render path, style/medium, palette/lighting, mood, exclusions, contradictory cues.
  - **Defects**: Warped anatomy/geometry, duplicated elements, seams, unintended watermarks, glitches.
  - **Typography**: Garbled/unreadable text, poor contrast, dense text baked into raster instead of Code/Vector or local overlay.
  - **Framing and consistency**: Composition, crop safe zones, cross-asset style/palette/character coherence.
  - **UI target vs. rendered**: Allows intentional real-data/component adaptations, scoping `Blocker`s to broken layout/overlap, severe contrast/legibility failures, or major design-system drift.
- **Output Format**: Grouped as `Blocker` (objective failures: wrong subject, violated exclusions, garbled text, structural/anatomical defects, broken framing/crop, severe set break, contradictory brief, broken UI layout/overlap/contrast/design-system drift, inspection gap), `Major`, and `Minor` (subjective taste stays `Major`/`Minor`). Includes Location, Issue, and Suggested Fix (naming the simplest fix class in Validate: `local post-process`, `targeted reference edit`, `prompt/regeneration`, or `code/CSS fix`, or specifying the brief revision during pre-gen review).
- **When Summoned**: Pre-gen review (`Large` Spec Review or `Medium` Combined Spec & Plan Review, scoped to the `02-spec.md` visual brief) under `image`, and Phase 7 Validate (`Medium`/`Large`) under `image` and `stitch-ui`.

#### 9. Video Critic (`video-critic.md`)
- **Role**: Read-only video/pre-production auditor reviewing pre-gen production briefs and shot lists in `02-spec.md` and rendered video/proxy (`<= 100 MB`), contact sheets, and `probe` JSON via `view_file`. Focuses on craft, continuity, audio, and quota, leaving checklist traceability to `verifier`. If playable video/audio cannot be inspected, reports a `Blocker` inspection gap (static contact sheets cannot verify motion or audio sync).
- **Review Lens**:
  - **Pre-gen**: Pacing math, atomic-shot feasibility (no overloaded multi-action/camera/rapid-cut traps), join strategy, audio-timestamp alignment, AI failure traps (dense baked text, complex hands/physics), zero-quota routing (Programmatic/3D over AI).
  - **Post-gen (Validate)**: Brief fidelity, temporal/character/lighting consistency, cut-seam continuity and duplicate-frame jumps, framing/aspect defects, caption legibility/safe zones, AI flicker/morphing/anatomy flaws, audio sync/levels/clipping, and `probe` conformance (resolution, fps, duration, streams).
- **Output Format**: Grouped as `Blocker` (objective failures: wrong subject/beat, violated exclusions, corrupt/mismatched stream, severe temporal/anatomical artifact, garbled text, glaring A/V desync/clipping, jarring seam/duplicate-frame jump, infeasible shot list, inspection gap), `Major`, and `Minor` (subjective taste stays `Major`/`Minor`). Fields: Location (shot ID or timestamp), Issue, and Suggested Fix (naming the cheapest fix first in Validate: `local FFmpeg trim/re-stitch/audio`, `code/3D re-render`, `targeted keyframe edit`, or `paid AI clip re-roll [requires Spend Gate]`, or naming the brief/shot-list revision during pre-gen review).
- **When Summoned**: Pre-gen review (`Large` Spec Review or `Medium` Combined Spec & Plan Review, scoped to `02-spec.md` brief/shot list) and Phase 7 Validate (`Medium`/`Large`) under `video`.

### What to Copy

- Start with four personas for software engineering: `skeptic`, `architect`, `code-reviewer`, and `verifier`. Add `fact-checker` whenever an agent writes configs, migrations, or docs that cite exact flags and paths.
- Keep each persona under 20 lines with a single clear job, and always pair it with an `aligned-decisions.md` file so fresh reviewers stop reopening settled debates.
- Use diff-only Round 2+ prompts so review loops stay fast and cheap.

---

## 6. Domain Profiles (Pluggable Specializations)

### Pattern and Why It Matters

An 8-phase lifecycle works for software, UI design, visual assets, video pipelines, and agent config repositories, as long as you don't cram domain-specific checklists into the core spine. Instead, the orchestrator loads one **medium profile** at intake. Each profile adds only the hooks, helper scripts, and specialist reviewers relevant to that domain.

If you primarily build software, `code` is your daily driver. The remaining entries (`stitch-ui`, `image`, `video`, and `jetski-config`) are included here as optional domain-adaptation examples showing how the same workflow spine handles design tools, media pipelines, spend gates, and prompt linting.

### Profile and Render-Path Routing Diagram

```mermaid
flowchart TD
    Intake["Intake: Identify Primary Deliverable Medium"]
    Code["code (Primary: Software, APIs, CLIs, Web Apps)"]
    Stitch["stitch-ui (On-Demand UI Module under code)"]
    Img["image (Primary or Loaded by code / video)"]
    Vid["video (Primary: Motion, 3D, AI, Hybrid)"]
    Cfg["jetski-config (Primary: Agent Rules & Skills)"]

    ImgPath["Image Routing: Code/Vector -> Hybrid -> Raster"]
    VidPath["Video Routing: Programmatic / 3D (Zero-Quota) -> AI / Hybrid"]
    Spend["Hard Human Spend Gate (All Paid Media APIs)"]

    Intake -->|"Software / App"| Code
    Code -.->|"UI opt-in or request"| Stitch
    Code -.->|"Custom visual assets"| Img
    Intake -->|"Visual assets"| Img
    Intake -->|"Video / Motion"| Vid
    Intake -->|"Agent configs"| Cfg

    Img --> ImgPath
    Vid -.->|"Keyframes / Plates"| Img
    Vid --> VidPath
    VidPath -->|"Paid AI video or audio"| Spend
```

### Quick-Scan Profile Roster

| Profile / Module | Type | Key Domain Hooks | Specialist Reviewer(s) | Helper Script | Canonical File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `code` | Primary | Throwaway spikes, paired tests, automated checks, UI walkthrough | `code-reviewer` (+`visual-critic` if UI/image) | Repo test/lint suite | `code.md` |
| `stitch-ui` | On-demand module under `code` | `DESIGN.md` anchor, paired `DESKTOP` + `MOBILE` previews, live screenshot diff | `visual-critic` | `stitch-tools.py` | `stitch-ui.md` |
| `image` | Primary (or on-demand) | Code/Vector -> Hybrid -> Raster routing, style anchor, PNG preview bridge | `visual-critic` | Local image tools | `image.md` |
| `video` | Primary | Zero-quota-first routing, 2D animatics, 3D previz, Hard Spend Gate, `<= 100 MB` proxy | `video-critic` | `video-tools.py` | `video.md` |
| `jetski-config` | Primary | Target-surface check, line/byte budgets, doc sync, post-merge install/sync | `prompt-hygiene` | `lint-config.sh` | `jetski-config.md` |

### Primary Profile: `code`

The stack-agnostic software engineering profile (`code.md`) covers libraries, CLIs, APIs, and web apps:

- **Ideation and Alignment**: Build throwaway spikes under `.workflow/<slug>/prototypes/` to compare architectures or de-risk unfamiliar APIs before locking `02-spec.md`.
- **Implement**: Pair every behavior change with automated tests, keep diffs focused on the spec, and never commit secrets or debug artifacts.
- **Validate**: Run all repo checks (tests, lint, typecheck, build, or a minimal reproducible smoke check if no test suite exists) plus an interactive walkthrough for UI apps. On `Small`, run automated checks plus a light self-check. On `Medium` and `Large`, summon stateless `code-reviewer` + `verifier` (plus `fact-checker` on `Large` or when external API/platform claims are involved).
- **Optional sub-modules**: Loads `image.md` on demand when an app needs custom visual assets, and offers one combined Alignment opt-in (`Skip Stitch` | `Stitch — One-shot` | `Stitch — Review options first`) for Google Stitch UI design on `Medium`/`Large` UI tasks.
- **Deliver**: Run release/deploy readiness checks and delegate Git commits, PRs, and merging to `08-deliver.md`.

### Optional Domain-Adaptation Examples

#### On-Demand UI Module: `stitch-ui` (under `code`)
Loaded strictly after Stitch is requested or opted into during Alignment (`stitch-ui.md`), keeping `code` as the primary profile:
- **Tooling**: Uses mounted native Stitch MCP tools when available, otherwise calls the zero-dependency Python helper `stitch-tools.py` (`doctor`, `projects`, `create-project`, `get-project`, `screens`, `get-screen`, `design-systems`, `upload-design-md`, `apply-design-system`, `generate`, `edit`, `variants`, `download`, `call`). Never silently drops Stitch if auth fails (uses `STITCH_RAW_API_KEY` for remote `X-Goog-Api-Key` headers and `STITCH_API_KEY` locally).
- **Visual Spec Loop**: Anchors existing-app uplifts on repo `DESIGN.md` (or extracts current tokens into `.workflow/<slug>/prototypes/stitch/DESIGN.md`). Generates paired `DESKTOP` + `MOBILE` screens by default in either `One-shot` mode (fold straight into `02-spec.md`) or `Review options first` mode (up to 2 to 3 visual directions, copied for side-by-side review alongside the Stitch canvas URL, pausing before locking the spec).
- **Implement and Validate**: Translates Stitch HTML and screenshots cleanly into the app's real components and state (never pasting raw Stitch blobs verbatim). Captures live desktop and mobile screenshots of the built app and passes built vs. approved Stitch pairs to `visual-critic` (using binary delta re-reviews on Round 2+). Never blindly retries mutating API calls after a timeout or HTTP 504 without checking `stitch-tools.py screens` first.

#### Visual Assets: `image`
Handles UI assets, multi-image sets, diagrams, and standalone raster images (`image.md`):
- **Render-path routing**: Picks the most deterministic path per asset first: (1) **Code/Vector** (SVG, HTML/CSS, Mermaid, Python plots) for diagrams, charts, geometric icons, and text-heavy graphics, (2) **Hybrid** (text-free generated art with negative space plus deterministic local text/logo overlay) for slides and banners, or (3) **Raster** (`generate_image`) for photography, illustrations, and photo edits.
- **Pre-gen and Implement**: Aligns on a visual brief before generating images. On multi-image sets, generates and sanity-checks one style anchor first before running the rest of the set. Uses targeted edits for localized defects and regenerates fresh instead of chaining degraded edits. Runs local finishing (crop, resize, format convert, crisp text overlay).
- **Validate**: Checks file dimensions and formats deterministically, renders Code/Vector outputs to PNG previews so `visual-critic` can inspect actual pixels (within the `<= 100 MB` binary viewer cap), and uses binary delta inputs on Round 2+.

#### Video Production: `video`
Handles motion graphics, headless 3D/CGI, automated AI video APIs/MCPs, and hybrid pipelines (`video.md`):
- **Zero-quota-first routing**: Prefers free deterministic paths per shot: (1) **Programmatic / Motion Graphics** (Remotion, HTML/Canvas + Playwright, Manim, FFmpeg), (2) **3D / Headless CGI** (Three.js, headless Blender, UE5 scripts), (3) **AI Generative Video** (automated API/MCP only), or (4) **Hybrid**.
- **Pre-prod ladder and helper script**: Runs `video-tools.py` (`doctor`, `probe`, `extract-frame`, `animatic`, `stitch`, `contact-sheet`) upfront. Breaks stories into atomic shots (1 primary action + 1 camera move, 4 to 10 seconds each). For AI/Hybrid projects, validates timing via audio-first scratch tracks, locks keyframes through `image.md`, assembles a timed 2D animatic, and optionally blocks camera rails in 3D graybox previz before spending API quota. Existing-footage-only edits take a local fast path straight through FFmpeg.
- **Hard Human Spend Gate (fail-closed)**: Across **all** tiers (`Small`, `Medium`, `Large`) and **all** paid external video or audio APIs, the agent must stage preview assets (keyframes or animatic `<= 100 MB`), pause with provider, item count, duration, resolution, and cost drivers, and wait for explicit approval. Zero silent paid retries are allowed (including Validate Round 2+), while free local FFmpeg/code/3D fixes still auto-loop normally.
- **Validate**: Runs `probe` and builds tiled contact sheets. If the master file exceeds `100 MB`, renders a low-bitrate `<= 100 MB` proxy for `video-critic` without modifying the master.

#### Agent Configs: `jetski-config`
Governs changes to Antigravity/Jetski rules, skills, manifests, hooks, and plugins (`jetski-config.md`):
- **Alignment**: Forces upfront target-surface verification across Antigravity's host surfaces (Desktop App, IDE, `agy` CLI, Web, and Mobile, including cloud remote sessions vs. local desktop control) before relying on host-only capabilities.
- **Review and Validate**: Adds `prompt-hygiene` at Spec Review, Plan Review, and Validate, and runs `lint-config.sh` (`0` errors) plus all script unit tests.
- **Deliver**: Verifies `README.md`, `docs/architecture.md`, and ADRs pre-commit, merges via `08-deliver.md`, and post-merge runs `./install.sh` plus full skill-directory remote sync.

### What to Copy

- Keep your core workflow generic and put stack-specific checks (tests, linters, UI screenshots, spend gates) into a small 15 to 25 line profile file.
- If your agent ever calls paid or quota-limited APIs, copy the **Hard Human Spend Gate** rule: preview first, batch approvals, and allow zero silent paid retries.

---

## 7. Safe Autonomous Git Branching and Merged Delivery

### Pattern and Why It Matters

Giving an agent Git access without guardrails usually fails in one of two ways: either it commits directly to `main` and leaves broken history, or it stops halfway with an unmerged branch and forces you to finish the PR manually every single time.

This workflow splits Git into two on-demand protocols loaded only inside real Git worktrees: **Phase 6 pre-edit branch isolation** (`git-branch.md`) and **Phase 8 merged delivery** (`git-deliver.md`). For Git-backed work, **merged into the default branch** is the definition of done, with strict fail-closed safety guards at every step.

### Git Branch and Merged PR Delivery Flowchart

```mermaid
flowchart TD
    P6["Phase 6 Entry (git-branch.md)"]
    Guard["Worktree + In-Progress Git Op Guard"]
    Branch["Fetch origin, Resolve Default, Auto-Stash Dirty Files, Checkout --no-track"]
    Build["Phase 6 Implement & Phase 7 Validate"]
    P8["Phase 8 Entry (git-deliver.md)"]
    Commit["Task-Scoped Commit + Post-Commit merge-tree Drift Check"]
    RemoteQ{"origin Remote Exists?"}
    PushPR["FF Push + Create or Reuse PR (--base default --head branch)"]
    Gate["Auto-Merge Gate: CI Checks + Fail-Closed Allowlist"]
    MergePR["gh pr merge -R --delete-branch --match-head-commit + Verify MERGED"]
    Sync["Fetch --prune + FF Local Default + Safe Branch Delete"]
    LocalMerge["Local-Only: merge-tree Check + --no-ff Merge (rollback on error)"]
    PauseP6["Pause: Resolve In-Progress Git Op or Ambiguous Default"]
    PauseBlocked["Pause: deliver_blocked (or deliver_irreversible on opt-out)"]
    Finish["Post-Merge Apply & Final Summary"]

    P6 --> Guard
    Guard -->|"In-progress op / ambiguous"| PauseP6
    Guard -->|"Clean"| Branch
    Branch --> Build --> P8 --> Commit --> RemoteQ
    RemoteQ -->|"Yes"| PushPR
    RemoteQ -->|"No (Local-Only)"| LocalMerge
    PushPR -->|"Opt-out or error"| PauseBlocked
    PushPR --> Gate
    Gate -->|"Conflicts / Failing Checks / Protected"| PauseBlocked
    Gate -->|"CLEAN or HAS_HOOKS and MERGEABLE"| MergePR
    MergePR -->|"Verified MERGED"| Sync --> Finish
    MergePR -->|"Not MERGED"| PauseBlocked
    LocalMerge -->|"Success"| Finish
    LocalMerge -->|"Conflict or error"| PauseBlocked
```

### Concrete Reference Implementation

#### Hard Git Invariants (Never Violated)
- Never commit or push directly to `<default>` (`main`/`master`).
- Never mutate local `<default>` before a merge succeeds.
- Never auto-rebase, force-push, amend pushed commits, or discard edits (`reset --hard`, `checkout --`, `stash drop`).
- Never bypass branch protection (`--admin`), never queue `--auto` merges, and never merge with failing checks, conflicts, or pending review requirements.

#### Phase 6: Pre-Edit Branch Setup (`git-branch.md`)
Before the first tracked file edit inside a Git repository:
1. **In-progress guard (fail-closed)**: Checks `$GIT_DIR` for `MERGE_HEAD`, `rebase-merge`, `rebase-apply`, `CHERRY_PICK_HEAD`, `REVERT_HEAD`, or `BISECT_LOG`. Pauses immediately if another Git operation is unfinished.
2. **Fresh base**: Fetches `origin`, resolves `<default>` via `origin/HEAD` (pausing if `main` and `master` are ambiguous), and checks for unpushed commits on `<default>`.
3. **Branch naming**: Uses `<type>/<slug>` (`feat`, `fix`, `docs`, `refactor`, `chore`), checking both local and remote refs and appending `-2`, `-3` on collision.
4. **Fail-closed auto-stash**: If unrelated dirty files exist outside `.workflow/<slug>/`, stashes them with a labeled timestamp (`wip-before-<branch> (<YYYY-MM-DD>)`) and verifies the stash SHA actually changed and the filtered worktree is clean before checking out.
5. **Isolated checkout**: Runs `git checkout --no-track -b <branch> origin/<default>` so pushes can never accidentally target `origin/<default>`.

#### Phase 8: Merged Delivery (`git-deliver.md` + `08-deliver.md`)
1. **Task-scoped commit**: Verifies a named non-default branch, stages task files explicitly (including `.workflow/<slug>/` only if `.workflow` is already tracked in that repo or requested), and commits.
2. **Post-commit drift check (no history rewrite)**: Fetches `origin` and checks `origin/<default>...HEAD`. If behind, runs `git merge-tree --write-tree --name-only` to detect conflicts cleanly without rebasing.
3. **Push and PR**: Fast-forward pushes `<branch>` and creates (or reuses) a single open PR with `--base <default> --head <branch>`.
4. **Fail-closed Auto-Merge Gate**:
   - Watches pending CI checks (`timeout 600 gh pr checks <pr> --watch --fail-fast`), pausing on any failure, cancellation, or timeout.
   - Re-queries `gh pr view` and requires **every** condition in the allowlist: `state == "OPEN"`, `isDraft == false`, `headRefOid == "$HEAD_SHA"`, `mergeable == "MERGEABLE"`, `mergeStateStatus` in `{"CLEAN", "HAS_HOOKS"}`, and `reviewDecision` not in `{"REVIEW_REQUIRED", "CHANGES_REQUESTED"}`.
   - Picks `--merge` if merge commits are enabled on the repo (else `--squash`), merges via `gh pr merge <pr> -R "$REPO_NWO" <strategy> --delete-branch --match-head-commit "$HEAD_SHA"`, and verifies `state == "MERGED"` before proceeding.
5. **Post-merge cleanup**: Runs `git fetch origin --prune`, fast-forwards local `<default>` (only if the working tree is clean and local `<default>` is an ancestor of `origin/<default>`), and deletes `<branch>` safely. On local-only repos without `origin`, runs `merge-tree` and a `--no-ff` merge with automatic `merge --abort` rollback on error.
6. **Blocked vs. Opt-Out States**: Conflicts, failing checks, branch protection, or merge queues pause cleanly as `deliver_blocked` (and bookmark the open PR for review). Explicit user opt-outs (`"PR only"`, `"don't merge"`, `"stay local"`) pause cleanly as `deliver_irreversible` so they are never misreported as failures.

### What to Copy

- Require your agent to check out `<type>/<slug>` with `--no-track` from fresh `origin/main` before its first file edit.
- Ban `git push --force`, `git reset --hard`, `git rebase`, and `gh pr merge --admin` unconditionally.
- If you want hands-off PR merging on personal repos, copy the fail-closed `gh pr view` allowlist (`MERGEABLE`, `CLEAN`/`HAS_HOOKS`, matching `headRefOid`, no failing checks).

---

## 8. Observability: State Machine, Progress Tracking, and Dashboard

### Pattern and Why It Matters

Multi-phase agent runs are hard to trust when you can't tell what phase the agent is in, which reviewers ran, what they flagged, or why it paused. On the other hand, asking an LLM to hand-format Markdown tables and HTML dashboards on every turn wastes thousands of tokens and produces inconsistent layouts.

The solution is a **single canonical state file** (`state.yaml` + `aligned-decisions.md`) fed into a **zero-dependency deterministic renderer** that drives every visibility surface at once.

### State-to-Surfaces Data-Flow Diagram

```mermaid
flowchart LR
    State["state.yaml (phase, status, pause, timing, gates, reviews)"]
    Dec["aligned-decisions.md (settled choices & waivers)"]
    Render["render-progress.py (zero-dependency Python 3 normalizer)"]
    Chrome["Surface 1: Native Checklist & Live Focus (update_steps + update_focus)"]
    Dash["Surface 2: Living HTML Mission Control HUD (dashboard-template.html)"]
    Chat["Surface 3: Chat Badge & Compact Markdown Mini-Table"]

    State --> Render
    Dec --> Render
    Render --> Chrome
    Render --> Dash
    Render --> Chat
```

### Concrete Reference Implementation

For any scaffolded `.workflow/<slug>/` initiative (`progress-tracking.md`), the orchestrator updates `state.yaml` (`skills/creation-workflow/references/templates/state.yaml`) at each phase transition, review round launch/completion, and pause gate, then runs `render-progress.py`:

- **Surface 1 (Native Chrome)**: Outputs exact JSON for `update_steps` (phase checklist) and `update_focus` (live status line, idempotently prefixed with `[CW] `).
- **Surface 2 (Living HTML Side-Pane Dashboard)**: Injects the normalized view model (KPI counts, 8-segment progress rail, status-gated Active Focus hero, interactive phase stepper, `Reviews` / `Decisions` / `Artifacts` tabs, and a docked Markdown reader) into `assets/dashboard-template.html` and updates the artifact in place via `--mode update`, followed by a 1-line comment edit via the file-editing tool so the side-pane viewer reloads without the LLM outputting HTML.
- **Surface 3 (Chat Visibility)**: Outputs a compact Markdown mini-table (`Initiative | Phase | Up Next | Latest Review | Resolutions / Gate | Artifacts`) pasted verbatim into chat on completed transitions, completed review rounds, and pause gates.

Unscaffolded `Small` tasks skip `state.yaml` and `render-progress.py`, keeping overhead tiny with just the 1-line badge, `[CW] ` focus line, native checklist, and brief chat updates.

### What to Copy

- Store workflow state in one structured YAML or JSON file (`phase`, `status`, `gates`, `reviews`, `pause`) rather than trying to infer status from chat history.
- Use a small Python script to render status tables or HTML dashboards from that state file instead of letting the model hand-format progress reports.

---

## 9. Companion Policies and Config Hygiene

Beyond the creation workflow spine, Andy pairs three lightweight companion systems that keep everyday communication clean and prevent workflow configs from rotting over time.

### Human-Facing Writing Policy (`human-writing`)

**Pattern and Why It Matters**: LLM prose has recognizable fingerprints (chatbot openers, dramatic fragments, forced three-item lists, inflated hype words, strings of em dashes). Yet applying prose cleanup to code, configs, or agent prompts destroys precision and breaks strict formatting.

The workflow splits writing guidance into two layers:
- **Always-on rule** (`rules/human-writing.md`): Keeps routine chat replies concise and cliché-free, enforces the hard exclusion boundary, and delegates to the full skill when drafting or rewriting external messages (emails, SMS/IM, docs, memos) or long reports.
- **On-demand skill** (`skills/human-writing/SKILL.md`): Loads three focused references (`patterns.md`, `voice.md`, `channels.md`) and runs in three modes: **Draft**, **Rewrite** (with a clean-text no-op rule so natural prose is left untouched), and read-only **Audit**.

Core guardrails built into `human-writing`:
1. **Strict Exclusion Guard**: Refuses by default to rewrite agent-consumed configs (`GEMINI.md`, `AGENTS.md`, `rules/*.md`, `skills/**/SKILL.md`, `references/**/*.md`), subagent payloads, source code, schemas, logs, diffs, or verbatim quotes unless explicitly overridden. Human-facing repo docs (`README.md`, user guides, ADRs) allow prose cleanup while keeping code blocks, paths, and technical tokens exact.
2. **Tone Precedence**: (1) Explicit tone/length requested by the user, (2) source author's voice on third-party prose, (3) channel register (`email`, `sms`, `doc`, `report`), (4) PII-free personal voice baseline.
3. **Tiered Pattern Filter and Replacement Traps**: Cuts Tier 1 AI tells on sight, fixes Tier 2 tells only when clustered (2+ in a short message or single paragraph), and bans replacement traps (never swap em dashes for semicolons, never invent generic active subjects, never fabricate specifics or fake quirks).

<!-- anti-pattern-examples:start -->
| Tell Category | Examples Cut or Avoided | Better Alternative |
| :--- | :--- | :--- |
| Tier 1: Chatbot residue | "Great question!", "I'd be happy to help!", "Hope this helps!" | Lead directly with the answer |
| Tier 1: Staged run-ups | "Here's the thing:", "It's worth noting that..." | State the point directly |
| Tier 1: Binary contrast | "It's not just X—it's Y." / "Less about X, more about Y." | Say what it actually is |
| Tier 1: Puffery / hype | "game changer", "seamless", "cutting-edge", "unlock" | Describe the concrete behavior |
| Tier 1: Meta-narration | "In this section, we will explore...", "The table below compares..." | Start directly with the content |
| Tier 2 (when clustered) | Forced triads ("fast, reliable, and scalable"), `utilizes`/`leverages`, stacked em dashes, emoji headings | Plain verbs (`uses`), commas/periods, meaningful items only |
<!-- anti-pattern-examples:end -->

4. **Silent Fact and Commitment Preservation Checklist**: Before returning any draft or rewrite, silently checks that numbers, dates, names, links, technical tokens, commitments, caveats, and opinion strength match source notes verbatim with zero unstated additions.

### Conversation Closing Policy (`conversation-closing`)

`rules/conversation-closing.md` solves a small but real workflow paper cut when running many parallel agent threads: knowing at a glance which threads are completely finished and safe to archive.

- **When to include**: Only on top-level chat replies when every requested goal is finished, no follow-up action remains, and Git-backed changes are merged into the default branch. Ends with an explicit archive-readiness line (asking whether the user wants to archive the conversation or do something else).
- **When to skip**: Mid-task turns, questions, paused/blocked gates, open unmerged PRs, quick one-off Q&A, subagent replies, and external deliverables (emails, docs, memos).

### Deterministic Config Hygiene and Self-Testing

Prompt repositories decay quickly unless hygiene rules are enforced mechanically. Three pieces keep `agent-workflows` healthy:

- **`lint-config.sh`**: Runs before every commit to enforce:
  - Rule and skill YAML frontmatter (`trigger` on `rules/*.md` and `.agents/rules/*.md`, plus matching `name` and non-empty `description` on skills, while third-person description phrasing is checked by `prompt-hygiene`).
  - Soft line and single-file byte caps (`50 L / 3,000 B` rules, `120 L / 6,000 B` skills, `150 L / 7,500 B` references) plus Antigravity's non-bypassable `24,000 B` platform rule cap, with boundary-safe `<!-- budget-exception: reason -->` support.
  - `.agents/rules.json` and `.agents/skills.json` schema and target-path validation.
  - Relative Markdown link integrity across repo docs.
  - Documentation sync verifying `README.md` covers all categories (rules, manifests, skills, phases, personas, profiles, templates, assets, and scripts) and `docs/architecture.md` stays current across rules, manifests, skills, profiles, personas, assets, and scripts.
- **`init-initiative.sh`**: Idempotently scaffolds `.workflow/<slug>/` (`--title`, `--size`, `--medium`, `--dir`) without overwriting existing files.
- **Unit Test Suite (`tests/`)**: Zero-dependency Python `unittest` suites covering `tests/test_lint_config.py`, `tests/test_render_progress.py`, `tests/test_stitch_tools.py`, and `tests/test_video_tools.py`.

### What to Copy

- Add a short writing rule that cuts AI filler phrases and explicitly protects code, schemas, and agent configs from prose rewrites.
- Write a 30-line lint script for your own agent config repo checking file line/byte caps and broken relative links so your instructions never silently bloat.

---

## 10. Adoption Playbook and Starter Templates

### Phased Rollout Ladder

Trying to adopt an entire multi-phase system on Day 1 feels heavy. Build it in three steps:

1. **Day 1 (15 minutes)**: Drop **Template 1** (short always-on rule) and **Template 2** (one-decision-at-a-time alignment) into your global agent instructions. Require feature branches before editing tracked files.
2. **Week 1 (30 minutes)**: Add `.workflow/<slug>/aligned-decisions.md` (**Template 4**) plus three short persona files (`skeptic`, `code-reviewer`, `verifier`) and start spawning fresh read-only subagents with **Template 3** before merging non-trivial PRs.
3. **Week 2+ (optional)**: Split medium/large specs (`02-spec.md`) and plans (`03-plan.md`), add a combined Spec + Plan review gate, wire up automated Git/PR delivery rules, and add a small lint script to cap rule file sizes.

### Cross-Tool Mapping Table

Every concept in this guide maps cleanly to other major coding agents:

| Workflow Concept | Antigravity (This Repo) | Claude Code | Cursor | Codex / Generic CLI Agent |
| :--- | :--- | :--- | :--- | :--- |
| Always-on rules (Tier 1) | `rules/*.md` (`trigger: always_on`) + `GEMINI.md` | Root `CLAUDE.md` (keep `<= 50` lines) | `.cursor/rules/*.mdc` (`alwaysApply: true`) | Root `AGENTS.md` (keep `<= 50` lines) |
| On-demand skills (Tier 2) | `skills/*/SKILL.md` + `.agents/skills.json` | `.claude/skills/*/SKILL.md` or `.claude/commands/` | `.cursor/rules/*.mdc` (description-triggered) | `docs/workflows/*.md` linked from `AGENTS.md` |
| Deep phase / profile docs (Tier 3) | `skills/*/references/{phases,profiles,personas}/` | Subfiles under `.claude/skills/` read on demand | Separate Markdown files referenced by `.mdc` rules | Modular `docs/workflows/{phases,personas}/` |
| Structured alignment questions | `ask_question` tool | Interactive prompt / numbered single-decision choices | Chat single-decision options | Numbered single-decision CLI options |
| Stateless read-only reviewers | Fresh read-only subagent (e.g., `research` subagent) | Subagent (`Agent` tool / read-only `Explore` or custom agent) | Fresh read-only agent tab or subagent | Separate read-only subagent or clean fresh session |
| Per-task state & decisions | `.workflow/<slug>/` (`state.yaml`, `aligned-decisions.md`) | `.workflow/<slug>/` (same) | `.workflow/<slug>/` (same) | `.workflow/<slug>/` (same) |
| Config linting | `lint-config.sh` + `tests/` | Pre-commit / CI script checking `CLAUDE.md` budgets | Pre-commit / CI script checking `.mdc` budgets | Pre-commit / CI script checking `AGENTS.md` budgets |

### Copy-Pasteable Starter Templates

#### Template 1: Always-On Workflow Rule

<details>
<summary>Expand copy-pasteable always-on rule (drop into CLAUDE.md, AGENTS.md, or .cursor/rules/)</summary>

```markdown
# Engineering Workflow Invariants

Before writing specs, plans, or editing code (including mid-chat pivots from Q&A into building):

1. **Right-size first**:
   - **Small** (1-file fix or clear tweak): Write a 2-5 bullet inline alignment summary, implement, run checks, deliver. If open-ended or subjective, pause and ask 2-3 quick decisions first.
   - **Medium** (multi-file feature or refactor): Write `.workflow/<slug>/02-spec.md` and `03-plan.md`, run a fresh stateless Spec + Plan review, implement, validate with tests + fresh `code-reviewer` and `verifier`, then deliver.
   - **Large** (architectural or cross-cutting change): Add Ideation, separate Spec Review before planning, Plan Review, and Validation.
   - Resize upward mid-flight if scope or risk grows beyond the current tier.
2. **Hands-off by default**: Auto-proceed between clean phases. Pause ONLY for ambiguity/close tradeoffs, tier resize, unresolved review Blockers at round cap, or irreversible/costly/blocked external actions.
3. **One decision at a time**: Never bundle multiple questions into one turn. Put one brief context block above a single decision with concrete options and mark your `(Recommended)` choice. Inspect the codebase before asking facts you can look up.
4. **Stateless reviews**: Never self-review non-trivial specs, plans, or diffs. Spawn fresh read-only subagents carrying only their persona instructions, `aligned-decisions.md`, and the target artifact (or diff on Round 2+).
5. **Feature branches only**: Never commit or push directly to `main`/`master` unless explicitly requested. Create `<type>/<slug>` from fresh `origin/main` before the first edit and deliver via PR. Never force-push or bypass branch protection.
```

</details>

#### Template 2: Grill-Me Single-Decision Alignment Prompt

<details>
<summary>Expand copy-pasteable Grill-Me alignment prompt (paste at the start of any fuzzy task)</summary>

```markdown
Before we write a spec or touch code, interview me to lock down high-leverage decisions for this task:

1. First, inspect the workspace for any facts you can verify yourself. Do not ask me things you can look up in the repo.
2. Auto-resolve obvious low-risk defaults in the spec (do not ask about them, and do not mark unconfirmed defaults as locked decisions so reviewers can still challenge them).
3. Order the remaining open decisions as a tree, working root-first so each answer prunes the largest downstream subtree.
4. Ask **one single decision per turn**:
   - Place one brief context block right above the question (no prior-answer recaps).
   - Provide concrete options and mark your `(Recommended)` choice.
   - Recompute the next highest-leverage question after each answer.
5. Record every choice I confirm in `.workflow/<slug>/aligned-decisions.md`.
6. If prose cannot settle a branch, offer a fast throwaway prototype spike first.
7. If I say "pick defaults", log the delegation, apply your recommended defaults, and write the spec immediately.
```

</details>

#### Template 3: Stateless Reviewer Subagent Prompt

<details>
<summary>Expand copy-pasteable stateless reviewer prompt (use for Round 1 full and Round 2+ delta subagents)</summary>

```markdown
You are a fresh, read-only reviewer auditing this artifact with zero prior conversation context.

Read ONLY:
1. Your persona instructions below.
2. `.workflow/<slug>/aligned-decisions.md` (settled user choices and waivers).
3. Target input:
   - Round 1 (Full): `<path-to-spec-plan-or-diff>`
   - Round 2+ (Delta): Open Blocker/Major findings from Round N-1 + exact diff since Round N-1 only. Verify prior fixes and flag ONLY unresolved items or new regressions.

Rules:
- Respect every settled choice in `aligned-decisions.md`. Never re-litigate settled choices unless they contradict a newly discovered hard constraint.
- Group findings strictly as:
  - **Blocker**: Must fix before advancing (broken invariant, bug, security flaw, false factual claim, missing requirement).
  - **Major**: Material quality improvement (fix if straightforward or log deferral rationale).
  - **Minor**: Polish or cleanup (never blocks).
- For every finding, include: Location, Issue (or Claim + Evidence for Fact Checker), and Suggested Fix.

Persona:
<paste one 10-20 line persona definition from Section 5: Skeptic, Architect, Code Reviewer, Verifier, or Fact Checker>
```

</details>

#### Template 4: Aligned Decisions Log

<details>
<summary>Expand copy-pasteable aligned-decisions.md starter skeleton</summary>

```markdown
# Aligned Decisions: <initiative-slug>

Settled choices and explicit waivers. Reviewers: do not re-litigate these unless they contradict a newly discovered hard constraint.

- **<Decision Topic> (<YYYY-MM-DD>)**: <What the user confirmed and why.>
- **<Explicit Waiver> (<YYYY-MM-DD>)**: Waived `<Reviewer>` finding `<short summary>` because `<rationale>`.
```

</details>
