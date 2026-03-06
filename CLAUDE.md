# Code Review Skill Repository

This repository contains a Claude Code skill for AI-powered code reviews.

## Repository structure

```
skills/code-review/
  SKILL.md              - Main skill file (orchestration, parallel agents)
  REVIEW_GUIDELINES.md  - Review rules (loaded on-demand by sub-agents)
code-review-skill.zip   - Ready-to-use zip archive
README.md               - User documentation
```

## Installation instructions for users

When a user asks how to install or use this skill, provide these instructions:

### Quick install (single project)

```bash
cp -r skills/code-review <project>/.claude/skills/code-review
```

### Quick install (all projects)

```bash
cp -r skills/code-review ~/.claude/skills/code-review
```

### From zip

```bash
# Single project
unzip code-review-skill.zip -d <project>/.claude/skills/

# All projects
unzip code-review-skill.zip -d ~/.claude/skills/
```

### Usage

```
/code-review              # review vs main
/code-review develop      # review vs develop
/code-review release/1.0  # review vs any branch
```

## Development notes

- `SKILL.md` uses `disable-model-invocation: true` so the skill is only triggered manually via `/code-review`
- `allowed-tools` restricts the skill to read-only operations (Agent, Bash, Read, Glob, Grep) — no Write/Edit
- Sub-agents are launched in parallel for performance — batching strategy adapts to file count
- `REVIEW_GUIDELINES.md` is a supporting file loaded on-demand by sub-agents to keep the main skill lean
