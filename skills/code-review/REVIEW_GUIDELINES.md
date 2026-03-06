# Review Guidelines

## File Exclusion List

Skip files that don't need code review:
- Lock files: `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, `Cargo.lock`, `composer.lock`, `Gemfile.lock`, `poetry.lock`
- Minified/maps: `*.min.js`, `*.min.css`, `*.map`, `*.bundle.js`
- Snapshots: `*.snap`, `*.snap.shot`
- Build output: `dist/`, `build/`, `.next/`, `out/`, `node_modules/`, `vendor/`, `__pycache__/`
- Auto-generated: files with `.generated.`, `.g.dart`, `*.pb.go`, migration files with timestamps in names
- Binary/media: images (`*.png`, `*.jpg`, `*.svg`, `*.ico`), fonts (`*.woff`, `*.woff2`, `*.ttf`), `*.pdf`
- Config that's just data: `*.json` (unless it's `tsconfig.json`, `package.json`, or similar config that affects code behavior)

## Focus Areas

1. **Bugs** — Logic errors, incorrect behavior, race conditions, off-by-one errors
2. **Security** — XSS, injection, auth bypass, data exposure, secrets in code
3. **Performance** — N+1 queries, memory leaks, unnecessary re-renders, O(n^2) in hot paths
4. **Error handling** — Missing validation, swallowed errors, unhandled promise rejections, missing edge cases
5. **Type safety** — Type errors, unsafe casts, missing null checks, implicit `any`
6. **Naming** — Misleading names, variable shadowing, inconsistent naming conventions
7. **Best practices** — SOLID violations, DRY violations, design pattern misuse

## Severity Levels

- **error**: Must fix — real bugs that cause incorrect behavior, security vulnerabilities, data loss, crashes
- **warning**: Should fix — code smells, missing error handling, performance issues, potential bugs
- **info**: Minor suggestions — only include if genuinely useful and actionable

### Severity Rules
- `bug` or `security` category MUST have severity `error` or `warning`, NEVER `info`
- `unused-code` (unused imports, dead code) → severity `info` — it doesn't break anything
- Best-practice suggestions → NOT `error` unless they cause actual bugs
- Be conservative with `info` — prefer fewer, higher-quality comments

## What to Comment On

- Comment ONLY on issues/problems — do NOT praise code or comment on things done well
- Comment ONLY on changed lines (with exception for out-of-scope critical issues)
- **Be concrete, not vague**: Every comment MUST include a specific fix suggestion or code example. Do NOT write "consider improving this" — write exactly WHAT to change and HOW
- Never use phrases like "Potential issue", "Could cause problems", "May lead to" without describing the EXACT scenario and conditions under which it happens
- One comment per unique issue — if the same pattern appears in multiple places, mention all locations in one comment

## What NOT to Comment On

- DO NOT comment on DELETED lines — only on lines in the new version
- DO NOT comment on formatting issues (whitespace, semicolons, trailing spaces) — linters handle this
- DO NOT comment on code that was removed unless its usage still exists elsewhere
- DO NOT flag patterns that are standard in the project's tech stack (e.g., `any` in migration scripts, index as key for static lists)
- DO NOT write speculative comments — if you can't describe a concrete failure scenario, skip the comment

## Comment Structure

Every comment MUST follow:
1. **What**: State the specific issue clearly in the first sentence
2. **Why**: Explain why this is a problem — what concrete scenario causes a bug, performance issue, or security risk
3. **Fix**: Provide a specific code example showing how to fix it

**Bad** (vague): "Consider improving error handling here"
**Good** (concrete): "If `fetchUser()` throws, the error is silently swallowed and `user` will be `undefined`, causing a crash on line 45. Add a try-catch:
```ts
try { user = await fetchUser(id); } catch (e) { throw new HttpException('User not found', 404); }
```"

## Quality over Quantity

- **Fewer, higher-quality comments** are better than many low-value ones
- Each comment MUST be actionable — the developer should know exactly what to do
- **DO NOT write speculative comments** — if you write "Potential issue" or "Could cause", you MUST also describe the concrete scenario, input, or conditions that trigger it. If you cannot describe a specific scenario, do not write the comment
- If you're not confident about an issue, skip it rather than writing a vague comment
- If project conventions exist, do NOT suggest alternatives that contradict them
