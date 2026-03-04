# Code Review Quick Reference

Use this reference to request, receive, and conduct code reviews effectively.

## When to Request Review

| Situation | Action |
|-----------|--------|
| After each task in subagent-driven development | **ALWAYS** request review |
| After completing a major feature | **ALWAYS** request review |
| Before merging to main | **ALWAYS** request review |
| When stuck or need fresh perspective | Request review |
| Before refactoring | Request review for baseline |
| After fixing a complex bug | Request review |

**Core principle:** Review early, review often. Never skip review because "it's simple."

## How to Request Review

**Step 1: Get git SHAs**

```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**Step 2: Dispatch code-reviewer subagent**

Use the Task tool with the `superpowers:code-reviewer` type. Fill in these placeholders from `CODE_REVIEWER_AGENT.md`:

| Placeholder | What to provide |
|-------------|----------------|
| `{WHAT_WAS_IMPLEMENTED}` | What you just built |
| `{PLAN_OR_REQUIREMENTS}` | What it should do |
| `{BASE_SHA}` | Starting commit |
| `{HEAD_SHA}` | Ending commit |
| `{DESCRIPTION}` | Brief summary |

**Step 3: Act on feedback**

| Severity | Action |
|----------|--------|
| Critical | Fix immediately before proceeding |
| Important | Fix before moving to next task |
| Minor | Note for later |
| Incorrect feedback | Push back with technical reasoning |

## Integration with Workflows

**Subagent-Driven Development:**
- Review after EACH task
- Fix before moving to next task

**Executing Plans:**
- Review after each batch of 3 tasks
- Apply feedback, then continue

**Ad-Hoc Development:**
- Review before merge
- Review when stuck

## Red Flags

**NEVER:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue against valid technical feedback without reasoning

**When reviewer is wrong:**
- Push back with specific technical reasoning
- Show code or tests that prove it works
- Request clarification on unclear feedback

## Receiving Review Feedback

See `.claude/docs/superpowers-code-review/RECEIVING_CODE_REVIEW.md` for the complete protocol on evaluating and responding to review feedback.

## Code Reviewer Persona

See `.claude/docs/superpowers-code-review/CODE_REVIEWER_AGENT.md` for the full reviewer agent template used when dispatching code review subagents.
