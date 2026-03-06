# Code Review Skill for Claude Code

AI-powered code review skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Reviews only changed files on your branch, runs sub-agents in parallel for speed, and outputs actionable findings with concrete fix suggestions.

## Installation

### Quick install via [skills.sh](https://skills.sh)

```bash
npx skills add anthropics/code-review-skill
```

### Option A: For a single project

Copy the `code-review` folder into your project's `.claude/skills/` directory:

```bash
# From the repo root
cp -r skills/code-review .claude/skills/code-review
```

Or unzip the release:

```bash
unzip code-review-skill.zip -d your-project/.claude/skills/
```

### Option B: For all your projects (personal)

```bash
cp -r skills/code-review ~/.claude/skills/code-review
```

Or unzip:

```bash
unzip code-review-skill.zip -d ~/.claude/skills/
```

### Verify installation

Open Claude Code in your project and type `/code-review` — it should appear in autocomplete.

## Usage

```
/code-review                # review changes vs main branch
/code-review develop        # review changes vs develop
/code-review release/1.0    # review changes vs any branch
```

## What it does

1. **Fetches** latest remote state and detects changed files via `git diff`
2. **Filters** out lock files, build artifacts, snapshots, binaries, auto-generated code
3. **Reads** project context from `.review-agent.md` if present in the repo root
4. **Launches** parallel sub-agents to review file batches concurrently
5. **Collects** results, deduplicates findings, and outputs a consolidated review

## Review output

For each file with issues:

```
**src/auth/login.ts**

**[error] Line 42-45: Unhandled promise rejection in login flow** (error-handling)
If `verifyToken()` throws, the error is silently swallowed and `user` will be
`undefined`, causing a crash on line 50 when accessing `user.id`.

Fix:
  try {
    user = await verifyToken(token);
  } catch (e) {
    throw new UnauthorizedException('Invalid token');
  }
```

Ends with a summary:

```
Summary
- Files reviewed: 12
- Issues found: 5 (2 errors, 2 warnings, 1 info)
- Risk: medium (5/10) — auth flow changes with missing error handling
- Quality: good (7/10) — clean code structure, minor gaps in edge cases
- Recommendation: Fix error handling in auth before merging
```

## What it reviews

| Category | Examples |
|---|---|
| Bugs | Logic errors, race conditions, off-by-one |
| Security | XSS, injection, auth bypass, secrets in code |
| Performance | N+1 queries, memory leaks, O(n^2) in hot paths |
| Error handling | Missing validation, swallowed errors, unhandled rejections |
| Type safety | Unsafe casts, missing null checks, implicit `any` |
| Naming | Misleading names, variable shadowing |
| Best practices | SOLID/DRY violations, design pattern misuse |

## What it skips

- Deleted files
- Formatting issues (linter territory)
- Lock files, build output, snapshots, binaries
- Auto-generated code, migration files
- Speculative issues without concrete failure scenarios
- Standard project patterns

## Review-specific conventions

Create a `.review-agent.md` file in your repo root to define rules that apply **only during code review**. This is separate from `CLAUDE.md` (which is for general development context).

```markdown
# Review Conventions

## Files to skip during review
- `*.generated.ts` — auto-generated, don't review
- `src/legacy/**` — legacy module, only flag security issues
- `scripts/` — CLI scripts, don't flag missing error handling

## Project-specific rules
- We use `any` in migration scripts — don't flag it
- Index as key is acceptable for static lists
- Ignore TODOs in test files
- Focus on security issues in `src/api/` — this is the most critical area
```

The review will respect these conventions and won't suggest contradicting changes.

## Customization

### Skill files

| File | Purpose |
|---|---|
| `SKILL.md` | Main skill — orchestration logic, parallel agent dispatch |
| `REVIEW_GUIDELINES.md` | Review rules — loaded on-demand by sub-agents (severity, categories, comment structure) |

Edit `REVIEW_GUIDELINES.md` to adjust review strictness, add/remove categories, or change comment format.

### Frontmatter options

In `SKILL.md`, you can adjust:

```yaml
---
name: code-review
disable-model-invocation: true   # only manual /code-review trigger
allowed-tools: Agent, Bash, Read, Glob, Grep  # read-only, no code modifications
---
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Git repository with a remote
