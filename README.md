# git-commit-public — Claude Code skill

Publish one or more skills from `~/.claude/skills/` to their **own** public GitHub repo (repo-per-skill) — with a blocking safety scan, a self-bootstrapping audit, generated README/SETUP/CHANGELOG, and a versioned GitHub release. The public counterpart to [git-commit-private](https://github.com/mitchelfletcher11/git-commit-private). The target account is **detected at runtime** (`gh api user`) — never hardcoded.

## Install
```bash
mkdir -p ~/.claude/skills/git-commit-public && curl -sf \
  https://raw.githubusercontent.com/mitchelfletcher11/git-commit-public/main/SKILL.md \
  -o ~/.claude/skills/git-commit-public/SKILL.md
```

On first run the skill self-bootstraps (**Step 0 — Preflight**): it detects the GitHub CLI (`gh`), its auth status, and your account login, prompting to install/authenticate whatever is missing. See **SETUP.md** for the manual reference.
