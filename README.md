# Agent Team Skill

A critical gatekeeper skill for [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams). Evaluates whether teams are the right approach for your task and generates optimized team composition prompts when they are.

**The default answer is NO.** Teams cost 3-5x more tokens than subagents. This skill ensures you only use them when they genuinely add value.

## Installation

```
/plugin install https://github.com/gjmunneke/agent-team-skill
```

## Usage

```
/agent-team-skill:agent-team
```

Or if installed locally:
```
/agent-team
```

Then describe your task. The skill will:

1. **Check prerequisites** (Claude Code v2.1.45+, agent teams enabled)
2. **Evaluate hard gates** (parallel structure + file separation)
3. **Check peer value** (if agents don't need to talk to each other, use subagents)
4. **Score 4 dimensions** (Peer Value, Scale, Isolation Level, Domain Diversity)
5. **Give a verdict**: NO GO / BORDERLINE / GO
6. **On GO**: generate a complete team composition prompt with monitoring guidance

## How It Works

### Decision Framework

```
Task -> Prerequisites OK? -> Gate 1: 4+ parallel units? -> Gate 2: File separation?
  -> Peer Value > 0? -> Score dimensions -> Verdict
```

**Hard Gates** (both must pass):
- **Parallel Structure**: 4+ work units that can run simultaneously
- **File Separation**: Each agent owns distinct files (no overlap)

**Peer Value Gate**: If agents don't need to communicate, challenge each other, or share findings, the answer is NO GO. Use `subagent-driven-development` or `dispatching-parallel-agents` instead.

**Scored Dimensions** (max 9 points):

| Dimension | Range | What it measures |
|-----------|-------|-----------------|
| Peer Value | 1-3 | How much agents benefit from challenging each other |
| Scale | 0-3 | Number of independent work units |
| Isolation Level | 0-2 | How independently agents can work |
| Domain Diversity | 0-1 | How many distinct expertise areas are involved |

**Thresholds**: 0-3 NO GO, 4-5 BORDERLINE (user decides), 6-9 GO

### Team Prompt Template

On GO, the skill generates a prompt with:
- **Context & World State** for each teammate
- **Coordination Rules** with mechanical escalation protocols
- **Per-Teammate assignments** with file ownership boundaries
- **Devil's Advocate role** (mandatory for 3+ teams) with minimum challenge requirements
- **Task Waves** with dependency tracking
- **Lead Behavior** rules (lead coordinates, never implements)
- **Abort Criteria** (when to kill the team and go sequential)

### Devil's Advocate

Every team of 3+ gets a mandatory challenger who:
- Raises minimum 2 substantive objections per teammate per wave
- Documents all objections to `team-output/OBJECTIONS.md`
- Never agrees out of politeness
- Runs on Opus for higher-quality challenges

### Anti-Rationalization

The skill includes tables of common rationalizations ("This is complex, so it needs a team") with reality checks, ensuring honest evaluation.

## When Teams Are Right

- Debugging with competing hypotheses across different systems
- Multi-lens code review (security + performance + test coverage)
- Cross-layer coordination where agents share findings
- Large-scale investigation where peer challenge improves outcomes

## When Teams Are Wrong (use subagents instead)

- Sequential work with tight dependencies
- Same-file edits (no file locking between teammates)
- Fewer than 4 independent work units
- Tasks where agents don't need to communicate
- Routine implementation with clear execution path

## Prerequisites

- Claude Code v2.1.45+
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in `.claude/settings.json` or shell
- For split-pane mode: tmux or iTerm2

## Files

- `skills/agent-team/SKILL.md` — Decision engine (265 lines)
- `skills/agent-team/TEAM-TEMPLATE.md` — Team prompt template (134 lines)

## License

MIT
