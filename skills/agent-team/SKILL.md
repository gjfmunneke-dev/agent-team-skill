---
name: agent-team
description: Use when considering whether to use Claude Code Agent Teams for a task — critically evaluates if teams are the right approach vs subagents/sequential, and generates optimized team composition prompts when they are
last-verified: 2026-03-17
---

# Agent Team

## Overview

A critical gatekeeper for Claude Code Agent Teams. Analyzes a task on hard gates and scored dimensions, gives an evidence-based go/no-go recommendation, and — only on GO — generates an optimized team composition prompt with monitoring guidance.

**The default answer is NO.** Teams are the exception, not the rule. Subagents cover 90% of cases better — cheaper, faster, simpler. Teams cost 3-5x more tokens (as of March 2026: a 3-agent 30-minute task uses approximately 300K-500K tokens vs 100K-150K for sequential execution). Teams are only recommended when the task demonstrably benefits from peer-to-peer communication, parallel hypothesis exploration, or cross-domain coordination that subagents cannot provide.

**Prerequisites:** Claude Code v2.1.45+, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in settings. Split-pane mode requires tmux or iTerm2 (not supported in VS Code terminal, Windows Terminal, Ghostty).

## Anti-Rationalization Patterns

Read these BEFORE evaluating any task. They are your primary defense against recommending teams when subagents are better.

| Rationalization | Reality |
|----------------|---------|
| "This is complex, so it needs a team" | Complexity does not equal parallelizability. Complex sequential work is worse with teams. |
| "More agents = faster" | More agents = more token cost + coordination overhead. 3 focused > 5 scattered. |
| "We can figure out file ownership later" | No. File conflicts cause silent overwrites. Define upfront or don't use a team. |
| "The agents will coordinate themselves" | They coordinate through a task list, not magic. Vague prompts produce vague work. |
| "I'll just monitor and fix issues" | If you're constantly fixing, the team structure is wrong. Stop and redesign. |
| "Teams are the advanced way to do things" | Teams are a tool, not an upgrade. Subagents are better for 90% of tasks. |
| "It's experimental but it'll probably work" | Experimental = no session resume, task status bugs, slow shutdown. Plan for failure. |

## Red Flags

| Thought | What to do |
|---------|-----------|
| "Let me just spawn a quick team" | Teams are never quick. Run the full gate + scoring evaluation. |
| "We only need 2 agents" | 2 agents = use subagents. Teams need 3+ for peer value to justify cost. |
| "All agents will edit the shared config" | Gate 2 FAIL. Redesign file ownership or use subagents. |
| "The agents can figure out dependencies at runtime" | No. Define task waves upfront. Runtime discovery = chaos. |
| "Skip the Devil's Advocate, we don't need challenge" | The DA is mandatory for 3+ teams. No challenge = no reason for a team. |

## When to Use

- User explicitly asks about or wants to use agent teams
- Task involves 4+ truly parallel work units where peer challenge adds value
- Debugging with competing hypotheses across different systems
- Multi-lens code review (security + performance + test coverage simultaneously)
- Cross-layer coordination where agents genuinely need to share findings

## When NOT to Use

- Sequential work with tight dependencies between steps
- Same-file edits (no file locking — last write wins)
- Fewer than 4 independent work units
- Routine implementation where execution path is clear
- Tasks where `subagent-driven-development` or `dispatching-parallel-agents` is sufficient

## Skill Input

When the user invokes `/agent-team`, gather sufficient information to evaluate:

1. **Task description** — what needs to be done (free text or plan document path)
2. **If insufficient detail**, ask targeted questions:
   - "What are the independent work units?"
   - "Which files/directories will be modified?"
   - "Are there multiple expertise domains involved?"
3. **Codebase analysis** — read relevant code to validate claims about parallelism and file separation. Do not trust assertions without verification.
4. **Prerequisite check** — verify `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` is set and Claude Code version is 2.1.45+. If not confirmed, warn the user that the generated prompt may not execute and proceed only on explicit acknowledgment.

NEVER skip the analysis phase. Even if the user says "just generate a team prompt", run the full evaluation first.

## The Process

```dot
digraph agent_team {
    "Analyze task" [shape=box];
    "Prerequisites OK?" [shape=diamond];
    "Warn user, get acknowledgment" [shape=box];
    "Gate 1: Parallel structure (4+ units)?" [shape=diamond];
    "Gate 2: File separation?" [shape=diamond];
    "NO GO + recommend alternative" [shape=box, style=filled, fillcolor="#ffcccc"];
    "Score 3 dimensions" [shape=box];
    "Peer Value = 0?" [shape=diamond];
    "NO GO: no team justification" [shape=box, style=filled, fillcolor="#ffcccc"];
    "0-3: NO GO" [shape=box, style=filled, fillcolor="#ffcccc"];
    "4-5: BORDERLINE" [shape=box, style=filled, fillcolor="#ffffcc"];
    "6-9: GO" [shape=box, style=filled, fillcolor="#ccffcc"];
    "Wait for user confirmation" [shape=box];
    "Generate team prompt from template" [shape=box];
    "Present prompt + monitoring cheat sheet" [shape=doublecircle];

    "Analyze task" -> "Prerequisites OK?";
    "Prerequisites OK?" -> "Gate 1: Parallel structure (4+ units)?" [label="yes"];
    "Prerequisites OK?" -> "Warn user, get acknowledgment" [label="no"];
    "Warn user, get acknowledgment" -> "Gate 1: Parallel structure (4+ units)?";
    "Gate 1: Parallel structure (4+ units)?" -> "NO GO + recommend alternative" [label="FAIL"];
    "Gate 1: Parallel structure (4+ units)?" -> "Gate 2: File separation?" [label="PASS"];
    "Gate 2: File separation?" -> "NO GO + recommend alternative" [label="FAIL"];
    "Gate 2: File separation?" -> "Peer Value = 0?" [label="PASS"];
    "Peer Value = 0?" -> "NO GO: no team justification" [label="yes"];
    "Peer Value = 0?" -> "Score 3 dimensions" [label="no"];
    "Score 3 dimensions" -> "0-3: NO GO" [label="0-3"];
    "Score 3 dimensions" -> "4-5: BORDERLINE" [label="4-5"];
    "Score 3 dimensions" -> "6-9: GO" [label="6-9"];
    "4-5: BORDERLINE" -> "Wait for user confirmation";
    "Wait for user confirmation" -> "Generate team prompt from template" [label="user: GO"];
    "6-9: GO" -> "Generate team prompt from template";
    "Generate team prompt from template" -> "Present prompt + monitoring cheat sheet";
}
```

## Phase 1: Hard Gates

Both must pass. If either fails: immediate NO GO with explanation and recommended alternative.

**Gate 1 — Parallel Structure:**

> Is there a meaningful parallel work structure?

- **PASS:** 4+ work units that can run simultaneously
- **FAIL:** Fundamentally sequential, tight dependency chains, or fewer than 4 independent units

**Gate 2 — File Separation:**

> Can agents work on non-overlapping files?

- **PASS:** Each agent can own distinct files/directories with no overlap
- **FAIL:** Multiple agents would need to edit the same files

For **read-only tasks** (review, research, analysis): Gate 2 automatically passes.

**Shared infrastructure files** (package.json, tsconfig, .env): These do not fail Gate 2 if only one agent writes at a time, coordinated through the lead. Note this in the team prompt's Coordination Rules.

**On FAIL**, recommend:
- `subagent-driven-development` for 3+ independent units needing central coordination
- `dispatching-parallel-agents` for embarrassingly parallel work
- `quick-change` for clear single-path changes
- Sequential execution for tightly coupled work

## Phase 2: Peer Value Gate

**If Peer Value = 0: automatic NO GO.** This is the core justification for teams over subagents. If agents do not need to talk to each other, challenge each other's work, or share findings, you are paying 3-5x token cost for zero additional value. Use `dispatching-parallel-agents` or `subagent-driven-development` instead.

## Phase 3: Scored Dimensions

Only reached if hard gates pass AND Peer Value > 0. Four dimensions, max 9 points.

| Dimension | Range | 0 | 1 | 2 | 3 |
|-----------|-------|---|---|---|---|
| **Peer Value** | 0-3 | (auto NO GO) | Single-angle review useful | Multi-angle review valuable | Competing hypotheses essential |
| **Scale** | 0-3 | 4 work units | 5-6 work units | 7-9 work units | 10+ work units |
| **Isolation Level** | 0-2 | Must sync mid-task frequently | Some sync at wave boundaries | Near-complete isolation |
| **Domain Diversity** | 0-1 | 1-2 expertise domains | 3+ distinct domains |

**Scoring directive:** When uncertain between adjacent scores, take the lower score. The default answer is NO.

**Domain rules:** A domain = distinct expertise requiring a different mental model. "Writing tests" within a feature is NOT a domain. "Test coverage review" as a primary analytical task IS a domain.

**Maximum team size:** 5 teammates + 1 lead. If 10+ work units, distribute across 4-5 teammates rather than spawning more.

**Thresholds:**
- **0-3: NO GO** — Use subagents or sequential. Explain why with specific alternative.
- **4-5: BORDERLINE** — Present trade-off and token cost. Wait for explicit user confirmation before generating prompt.
- **6-9: GO** — Generate team composition prompt.

## Phase 4: Present the Assessment

Always present the full assessment before generating any prompt:

```
## Agent Team Assessment

### Prerequisites
- Agent teams enabled: [YES/NO]
- Claude Code version: [version]

### Hard Gates
- Gate 1 (Parallel Structure): [PASS/FAIL] — [reasoning]
- Gate 2 (File Separation): [PASS/FAIL] — [reasoning]

### Peer Value Gate
- Peer Value: [0-3] — [reasoning]
- [If 0: NO GO — agents don't need peer communication]

### Scoring (only if all gates passed)
| Dimension | Score | Reasoning |
|-----------|-------|-----------|
| Peer Value | X/3 | [why] |
| Scale | X/3 | [X work units] |
| Isolation Level | X/2 | [sync requirements] |
| Domain Diversity | X/1 | [domains] |
| **Total** | **X/9** | |

### Verdict: [NO GO / BORDERLINE / GO]
[For NO GO: recommended alternative]
[For BORDERLINE: trade-off + "Shall I generate the team prompt?"]
[For GO: "Generating team composition prompt..."]
```

## Phase 5: Team Prompt Generator

Only on GO verdict (or BORDERLINE with user confirmation). Read the template from `TEAM-TEMPLATE.md` in this skill directory. Fill in every section based on the task analysis. No generic content — everything must be task-specific.

**Usage instruction:** Present the filled prompt to the user with: "Copy this prompt into a new Claude Code session with agent teams enabled."

**User override:** If the user insists on a team despite NO GO, generate the prompt but prefix it with a warning banner: "WARNING: The framework recommends against using a team for this task. Monitor closely and abort after Wave 0 if team dynamics are poor."

## Monitoring Cheat Sheet

Present this after the team prompt:

```
MONITORING CHEAT SHEET

Shortcuts:
  Ctrl+T        -> task list overview
  Shift+Down/Up -> cycle through teammates
  Shift+Tab     -> delegate mode (lead must not implement)
  Enter         -> view teammate session
  Escape        -> interrupt teammate

Intervention signals:
  - Teammate repeating same action       -> redirect via Shift+Down
  - Task status stuck "in_progress"      -> manually nudge (known bug)
  - File conflict detected               -> ABORT: stop team, fall back to sequential
  - Teammate working outside scope       -> interrupt + redefine
  - Devil's Advocate agreeing too easily  -> remind challenger role

Check-in rhythm:
  - Every 2-3 minutes: Ctrl+T
  - After each wave: validate before next wave
  - >5 min no progress: actively intervene

ABORT the team when:
  - 2+ teammates BLOCKED simultaneously
  - 3+ lead interventions in one wave
  - File conflict despite ownership rules
  -> Collect team-output/*.md, shut down, continue sequentially

Token cost (as of March 2026):
  - 3-agent 30-min task: ~300K-500K tokens (vs ~100K-150K sequential)
  - 5-agent team: ~5x sequential cost
  - If quality is low despite activity: stop and reassess
```

## Iron Rules

1. **Never generate a team prompt without completing gate + scoring evaluation.** No shortcuts, no "just generate it."
2. **Always present the full assessment before any prompt.** The user sees gates, scores, and verdict first.
3. **For BORDERLINE: wait for explicit user confirmation.** Do not auto-generate.
4. **Peer Value = 0 means NO GO.** No exceptions. Use subagents instead.
5. **Read code to validate claims.** Do not trust the user's assertion that tasks are parallel or files are separated.

## Technical Notes

- Agent teams are **experimental** — disabled by default, API may change
- Known limitations: no session resumption, task status lag, one team per session, no nested teams, slow shutdown
- TeamCreate/TeamDelete/SendMessage are undocumented — spawn teams via natural language
- This skill generates a prompt for the user to give Claude in a new session, not direct API invocations
- Scoring may vary between invocations — present reasoning per dimension so the user validates the logic

## Integration

- **Standalone skill** — invoked manually via `/agent-team`, not part of the orchestration protocol
- **Does not replace:** `subagent-driven-development`, `dispatching-parallel-agents`, or `quick-change`
- **Pairs with:** `writing-plans` (plan informs team structure), `verification-before-completion` (validate output)
