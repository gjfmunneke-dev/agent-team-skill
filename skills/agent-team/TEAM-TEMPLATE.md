# Agent Team Prompt Template

Fill in every section below based on the task analysis. No generic content — everything must be task-specific. Remove all placeholder text and instructions in brackets before presenting to the user.

---

## Team: [descriptive team name]

### 0. Context & World State

[Current codebase state — what exists, what is broken, recent changes]
[What has been tried/investigated and why it failed]
[Constraints discovered during planning]
[What NOT to do: rejected approaches, dead ends, files to avoid]

Do not repeat project conventions from CLAUDE.md — teammates load it automatically. Only include task-specific context that CLAUDE.md does not cover.

### 1. Coordination Rules

- **ESCALATION:** If you need to touch a file outside your domain: write `BLOCKED: [reason]` and STOP. Do not proceed.
- **ESCALATION:** If you encounter ambiguity not covered by your assignment: write `UNCLEAR: [question]` and STOP. Do not guess.
- **TIMEOUT:** If you write BLOCKED/UNCLEAR and get no response within 5 minutes: STOP working entirely.
- **SHARED FILES:** [List any shared infrastructure files (package.json, tsconfig, etc.) — only one agent writes at a time, coordinated through the lead]
- **REVIEW GATE:** [If applicable — risky work requires lead plan approval before implementing]

### 2. Teammates

**Lead** (model: Opus, current session)
Role: Coordination only. DO NOT implement. Enter Delegate mode (Shift+Tab) immediately.

**[name-1]** (model: Sonnet)
Assignment: [specific task with exact files, directories, scope]
File ownership: [exclusive files/directories — "Do not modify files outside this list"]
Definition of done:
- [ ] [deliverable 1]
- [ ] [deliverable 2]
- [ ] Run: [verification command]
- [ ] Write summary to `team-output/[name-1].md`

**[name-2]** (model: Sonnet)
Assignment: [specific task with exact files, directories, scope]
File ownership: [exclusive files/directories]
Definition of done:
- [ ] [deliverable 1]
- [ ] Run: [verification command]
- [ ] Write summary to `team-output/[name-2].md`

**[challenger-name]** (model: Opus) — DEVIL'S ADVOCATE
Assignment: [implementation task] + CHALLENGER role
File ownership: [exclusive files/directories]

Challenger protocol:
```
Your role is CHALLENGER. You do NOT easily agree with other teammates' approaches.
For every solution a teammate proposes:

1. Actively look for weak points, edge cases, and unexamined assumptions
2. Ask: "What if this is wrong?" and "What alternative have we not considered?"
3. Only agree when you can find no more legitimate objections
4. Document ALL objections to team-output/OBJECTIONS.md with:
   - The objection
   - Which teammate's work it targets
   - Category: correctness | performance | security | maintainability
   - Resolution: why the objection was valid or refuted
   - Status: OPEN | RESOLVED | OVERRULED

MINIMUM CHALLENGE REQUIREMENT: Raise at least 2 substantive objections per
teammate per wave before any work can be marked resolved. If you cannot find
2 legitimate objections, document why the work is exceptionally solid.

You do not block — you challenge. If your objections are refuted with good
arguments, accept that. But NEVER agree out of politeness or to avoid conflict.
```

Definition of done:
- [ ] [implementation deliverable]
- [ ] Run: [verification command]
- [ ] `team-output/OBJECTIONS.md` complete with all objections + resolutions
- [ ] Write summary to `team-output/[challenger-name].md`

> **For teams of 2:** Skip dedicated DA role. Both teammates get: "Actively challenge the other teammate's approach. Raise objections before agreeing. Document challenges in team-output/CHALLENGES.md."

### 3. Task Waves

**Wave 0 — Validation (read-only, always include for tasks involving code changes):**
- [Research/exploration tasks to validate team dynamics before committing to code]

**Wave 1 — [description] (no dependencies):**
- Task 1.1: [deliverable] -> [teammate] — done when: [criteria]
- Task 1.2: [deliverable] -> [teammate] — done when: [criteria]

**Wave 2 — [description] (blocked by Wave 1):**
- Task 2.1: [deliverable] -> [teammate] — done when: [criteria]

**Task sizing:** 5-30 minutes per task. Target 5-6 tasks per teammate.
- Too small (<5 min): coordination overhead exceeds value
- Too large (>30 min): no check-ins, risk of wasted effort
- Right size: self-contained unit that produces a clear deliverable

**Dependency flexibility:** For research/investigation tasks, Wave 2 content may change based on Wave 1 findings. Lead reviews Wave 1 output before confirming Wave 2.

### 4. Lead Behavior

- **DO NOT IMPLEMENT.** Coordination only.
- Enter Delegate mode (Shift+Tab) immediately after spawning
- Ctrl+T every 2-3 minutes for task overview
- After each wave: validate output before approving next wave
- **If Devil's Advocate agrees with everything in Wave 1:** INTERVENE. Unanimous agreement on complex work is a red flag, not a sign of quality.

### 5. Completion & Resilience

- **Done when:** all tasks complete + all verification commands pass + all `team-output/*.md` written
- **Teammates are ephemeral** — no session resume after `/resume` or `/rewind`
- **All intermediate work MUST be written to disk** (`team-output/` directory) — unwritten context is lost if a teammate is lost
- All `OBJECTIONS.md` items resolved or documented as OVERRULED
- Lead synthesizes results and runs final verification

### Abort Criteria

**ABORT the team and fall back to sequential execution when:**
- 2+ teammates BLOCKED simultaneously (team structure is wrong)
- 3+ lead interventions in a single wave (coordination overhead exceeds value)
- File conflict detected despite ownership rules (ownership split was insufficient)

When aborting: collect all `team-output/*.md`, shut down teammates, continue sequentially.

### 6. Cost & Permissions

- **Models:** [per teammate — Haiku for mechanical, Sonnet default, Opus for DA and high-stakes]
- **Pre-approve before spawning:** [list specific permissions needed]
  - File read/write in project directory
  - Shell commands teammates need (test runners, linters, build tools)
  - Any MCP server access
- **Goal:** zero permission prompts during execution
