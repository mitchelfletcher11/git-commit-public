# Setup — git-commit-public

The skill **self-bootstraps** these on first run (Step 0 — Preflight): it detects each prerequisite and prompts to resolve what's missing. This file is the manual reference.

## 1. GitHub CLI (`gh`)

Required — the skill creates repos and releases through it.

```bash
# macOS
brew install gh
# Debian/Ubuntu
sudo apt install gh
```

## 2. Authenticate `gh` to *your* account

```bash
gh auth login          # interactive: GitHub.com → HTTPS → browser/device flow
# or, non-interactively with an existing PAT (needs the 'repo' scope):
gh auth login --with-token < /path/to/token
```

The skill reads your login with `gh api user --jq .login` and publishes to **that** account (`[GH_ACCOUNT]` in the SKILL.md). It never assumes or hardcodes an account.

## 3. What gets published

- Only public files are staged: `SKILL.md` plus any assets the skill needs.
- Always excluded: `observations.md`, `last-check.md`, `.git/`, and operational/personal files.
- A blocking **safety scan** rejects home paths, real tokens/keys, emails, and the private-dotfiles repo name before anything is pushed.
- A blocking **self-bootstrapping audit** requires the skill being published to detect and prompt for its own prerequisites at runtime (so the receiving user needs nothing pre-arranged).

## 4. Companion skill

For snapshotting your *own* `~/.claude/` to a private repo (the inverse of publishing), see [git-commit-private](https://github.com/mitchelfletcher11/git-commit-private).
