<!-- Context: workflows/delegation | Priority: high | Version: 3.0 | Updated: 2025-04-21 -->
# Delegation — Bidirectional Contract

## Quick Reference

**Process**: Plan → Create context bundle → Delegate → Wait (with timeout) → Read result → Propagate → Cleanup

**Context bundle location**: `.tmp/sessions/{timestamp}-{task-slug}/context.md`
**Result report location**: `.tmp/sessions/{timestamp}-{task-slug}/result.md`

**Timeout by priority**: P1=5min · P2=15min · P3=30min · P4=60min

---

## Part 1: Sending Contract (Orchestrator → Subagent)

### Context Bundle Template

**Location**: `.tmp/sessions/{timestamp}-{task-slug}/context.md`

```markdown
# Task Context: {Task Name}

Session ID: {timestamp}-{task-slug}
Created: {ISO timestamp}
Status: in_progress
Priority: P1 | P2 | P3 | P4
Timeout: {N} min

## Goal
{The overarching user goal this task contributes to}

## Current Request
{What this specific subagent is being asked to do}

## Requirements
- {requirement 1}
- {requirement 2}

## Decisions Already Made
- {decision} — {rationale} — decided by {agent/user}

## Files to Touch
| File | Action | Reason |
|------|--------|--------|
| {path} | create/modify/delete | {why} |

## Context Files to Load
- context/core/standards/code.md       (code tasks)
- context/core/standards/tests.md      (test tasks)
- context/core/standards/docs.md       (doc tasks)
- context/core/workflows/review.md     (review tasks)
- context/generated/agent-registry.md  (if re-delegating)

## Constraints
{Important limitations, compatibility requirements, preferences}

## Progress Checklist
- [ ] {subtask 1}
- [ ] {subtask 2}

## Expected Output
{What the orchestrator expects back: files, analysis, report, etc.}

---
**Instructions for Subagent:**
{Step-by-step instructions. Be explicit. Do not assume context not listed above.}

**When complete:** Write result to `.tmp/sessions/{session-id}/result.md` using the Return Contract template.
```

### Delegation Process

**Step 1**: Create `.tmp/sessions/{id}/context.md` using template above.

**Step 2**: Determine timeout from priority:
| Priority | Timeout | When to Use |
|----------|---------|-------------|
| P1 | 5 min | Single file, trivial change, lookup task |
| P2 | 15 min | Multi-file, standard implementation |
| P3 | 30 min | Complex feature, architecture decisions |
| P4 | 60 min | Large-scale refactor, full feature, ML training |

**Step 3**: Delegate via task tool:
```javascript
task(
  subagent_type="{agent-id}",
  description="{brief one-line description}",
  prompt="""
    Read context from .tmp/sessions/{id}/context.md for full requirements.

    When complete, write your result report to .tmp/sessions/{id}/result.md
    using the Return Contract template in context/core/workflows/delegation.md.
  """
)
```

**Step 4**: Update manifest:
```markdown
| {session-id} | {agent} | {task} | P{n} | {N}min | in_progress | — |
```

**Step 5**: After subagent completes, read `.tmp/sessions/{id}/result.md`.

**Step 6**: Propagate result — copy relevant decisions, blockers, and file changes
into the context bundle of any downstream tasks that depend on this one.

**Step 7**: Update manifest row status → `success` / `partial` / `failed`.

---

## Part 2: Return Contract (Subagent → Orchestrator)

### ⚠️ MANDATORY for ALL subagents

Every subagent MUST write a result report upon task completion (success or failure).
No exceptions. The orchestrator cannot proceed without this file.

### Result Report Template

**Location**: `.tmp/sessions/{session-id}/result.md`

```markdown
# Result: {Task Name}

Session ID: {id}
Agent: {agent-name}
Completed: {ISO timestamp}
Status: success | partial | failed

## Summary
{1–3 sentences: what was accomplished, what was not, and why}

## Files Changed
| File | Action | Description |
|------|--------|-------------|
| {path} | created / modified / deleted | {what changed and why} |

## Decisions Made
| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| {decision} | {why chosen} | {what else was considered and why rejected} |

## Technology Used
| Tool / Library | Version | Why Chosen |
|----------------|---------|------------|
| {name} | {version or "latest"} | {reason} |

## What Was NOT Completed
| Item | Reason |
|------|--------|
| {task or requirement} | blocked / out of scope / needs user input / timed out |

## Feedback for Orchestrator
{
  Critical information the orchestrator needs to steer remaining tasks:
  - Unexpected findings that affect downstream work
  - Blockers that require a different agent or user decision
  - Assumptions made that should be validated
  - Performance or security concerns observed
}

## Suggested Next Action
Agent: {recommended agent for the next logical step}
Task: {specific description of what to do next}
Context to pass: {key facts from this result the next agent will need}
```

### Return Contract Rules

1. **Always write result.md** — even on failure. Especially on failure.
2. **Be specific about files** — list every file touched, not just "several files modified".
3. **Document every decision** — if you chose library A over B, say why.
4. **Surface blockers clearly** — do not bury blockers in the summary paragraph.
5. **Suggest the next agent** — you know what you just did; recommend who should continue.
6. **Never leave result.md empty** — a minimal result is better than no result.

---

## Part 3: Orchestration Manifest

The orchestrator maintains a manifest to track all delegated sessions.

**Location**: `.tmp/sessions/manifest.md`

```markdown
# Orchestration Manifest

Goal: {user's overarching goal}
Orchestrator: openagent
Started: {ISO timestamp}
Status: in_progress | complete | failed

## Sessions

| Session ID | Agent | Task | Priority | Timeout | Status | Result File |
|------------|-------|------|----------|---------|--------|-------------|
| {id} | {agent} | {task description} | P{n} | {N}min | pending / in_progress / success / partial / failed | .tmp/sessions/{id}/result.md |

## Aggregated Findings

### Files Changed (all sessions)
{Updated as each result.md is read}

### Key Decisions (all sessions)
{Updated as each result.md is read}

### Active Blockers
{Items from result.md "What Was NOT Completed" that affect remaining tasks}
```

---

## Part 4: Cleanup

After all sessions complete and user confirms:

```
1. Ask user: "All tasks complete. Clean up session files at .tmp/sessions/?"
2. If approved:
   - Delete all .tmp/sessions/{id}/ directories
   - Delete manifest.md
   - Retain tasks/subtasks/{feature}/ (permanent task records)
```

**Never delete task files** in `tasks/subtasks/` — those are permanent project artifacts.
Only clean up `.tmp/` working files.
