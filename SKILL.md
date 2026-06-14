---
name: git-commit-public
description: >
  Publish one or more skills from ~/.claude/skills/ to their OWN public GitHub
  repository (repo-per-skill), with a mandatory safety scan, setup documentation
  so other users reproduce the exact behaviour, and a versioned GitHub release.
  Use when the user wants to share/release a skill publicly. This is the public
  counterpart to git-commit-private (which snapshots all of ~/.claude/ to the
  private dotfiles repo) — do NOT use this for private backups.
allowed-tools: Bash, Read, Write
---

# git-commit-public

Publish skills to public, **per-skill** repos — safely, with setup docs and
releases. The public counterpart to `git-commit-private`.

One repo per skill. The target GitHub account is **detected at runtime** (Step 0),
never hardcoded — it is referred to below as `[GH_ACCOUNT]`. Substitute your
detected login wherever `[GH_ACCOUNT]` appears.

## When to use
- The user asks to **publish / release / share** a skill publicly.
- Do NOT use for private dotfile backups → that's `git-commit-private`.

## Inputs
Skill name(s) to publish. Default target repo = the skill name; the user may
override per skill.

---

## Step 0 — Preflight: detect your GitHub account + tooling (BLOCKING)

This skill pushes to *your* GitHub account via `git` + the `gh` CLI. It works even if the
user has **never used GitHub before** — detect each prerequisite and build it, never assuming
an account, `git`, or `gh` already exists.

```bash
command -v git >/dev/null 2>&1 && echo "GIT_OK" || echo "NO_GIT"
command -v gh  >/dev/null 2>&1 && echo "GH_OK"  || echo "NO_GH"
gh auth status >/dev/null 2>&1 && echo "AUTH_OK" || echo "NO_AUTH"
gh api user --jq .login 2>/dev/null || echo "NO_LOGIN"
```

- **`NO_GIT`** → git isn't installed (required — `gh` pushes through it). Give the one install command for their platform (`brew install git`, `sudo apt install git`, …) and stop until present.
- **`NO_GH`** → the GitHub CLI isn't installed. Give the one install command (`brew install gh`, `sudo apt install gh`, …), then stop until it's present.
- **`NO_AUTH` / `NO_LOGIN`** → prompt: *"`gh` isn't authenticated. Run `gh auth login` now? (publishing pushes to your account)"* — `gh auth login` walks a first-timer through the browser flow and provisions credentials. If the user has **no GitHub account at all**, point them to <https://github.com/signup> first. Do not proceed until `gh auth status` passes.
- **`GH_OK` + `AUTH_OK`** → capture the login from `gh api user --jq .login` as **`[GH_ACCOUNT]`**. Use it for every `gh`/URL reference in the steps below. Confirm with the user once: *"Publishing to **[GH_ACCOUNT]** — correct?"*

Only `[GH_ACCOUNT]` from this step is used downstream — there is no default account.

---

## Step 1 — Safety scan (BLOCKING)

For each skill, scan every file for content that must never go public:

```bash
SKILL=<skill>
grep -rInE 'claude-dotfiles|/home/[a-z]|/Users/[a-z]|github-token|libraries-io-key|stackoverflow-key|ghp_[A-Za-z0-9]|gho_[A-Za-z0-9]|github_pat_|sk-ant-|AKIA[0-9A-Z]|-----BEGIN|@gmail|Bearer [A-Za-z0-9]' \
  ~/.claude/skills/"$SKILL" --exclude-dir=.git
```

Classify each hit:
- **HARD BLOCK** — an absolute home path (`/home/<user>`, `/Users/<user>`), the
  private repo name `claude-dotfiles`, a real token/key value, or an email.
  STOP, print the file+line, and fix it: replace home paths with `$HOME`/`~`;
  derive remotes from `git -C ~/.claude remote get-url origin`; never inline a
  token. Re-run until clean. **Do not proceed for that skill until clean.**
- **ALLOWED** — a *tilde credential path* like `~/.claude/github-token` used as a
  documented convention, or the repo's own `raw.githubusercontent.com` URL.
  Fine — but it MUST self-bootstrap per the audit (Step 2), with SETUP.md (Step 5) as backup.
- **META (not a leak)** — when scanning **this skill itself** (or any skill that
  defines a secret-detection regex), the scan will match the *pattern strings*
  inside its own grep — `claude-dotfiles`, `ghp_…`, `gho_…`, `sk-ant-`, `@gmail`,
  `-----BEGIN`, etc. These are the detector's definition, not real secrets. Confirm
  each hit sits inside a regex/code fence describing the scan, then treat it as
  ALLOWED. A literal token *value* (real digits/letters after `ghp_`) is still a
  HARD BLOCK — only the bare pattern is meta.

Also confirm scrub status with the existing public repos (a published skill may
already be live): clone shallow and grep before assuming a repo is clean.

---

## Step 2 — Self-bootstrapping audit (BLOCKING)

**The contract: in an agentic workflow the user does NOT read `SETUP.md` — they
invoke the skill and answer prompts while the agent does the work.** So a
published skill must **detect every prerequisite at runtime and PROMPT to set it
up**, the agent doing it — never silently skip, assume a file/account/tool exists,
or rely on the user having read docs. *Documentation nobody reads is not completeness.*

So every published skill MUST contain a **Preflight (first-run setup)** section in
its `SKILL.md` that, for each prerequisite:
1. **detects** whether it's present (the git repo, the token, the hook, a
   dependency, a companion script, another skill…);
2. if missing, **prompts the user** in one line — *what it is, why it's needed,
   "set it up now? (I'll do it)"*;
3. on yes, **the agent runs the setup** (write the file, merge the hook, install
   the dep, `git init` + add remote + write the token…);
4. if it's an **optional** feature the user declines, say so once and continue —
   never silently no-op without telling them it exists.

**Security gate (non-negotiable):** before the setup step **writes or downloads
any script, or wires any hook** — i.e. installs executable code that will run on
the user's machine — it MUST first show a clear **warning** (what the code does,
the exact path it writes to, that it's executable, and for a hook that it runs on
*every* prompt) and get the user's **explicit** confirmation. Never install
executable code silently, on an implied yes, or bundled into a larger "yes".

Surface every external dependency, then confirm each has a **detect→prompt→setup**
path in the SKILL.md:

```bash
SKILL=<skill>
grep -rInoE '~/\.claude/[A-Za-z0-9._/-]+|\$HOME/\.claude/[A-Za-z0-9._/-]+|/scripts/[A-Za-z0-9._-]+|[A-Za-z0-9._/-]+\.sh|settings(\.json|\.snippet)|UserPromptSubmit|hooks|github-token|ANTHROPIC_API_KEY|[A-Z_]{3,}_KEY|(^|[^a-z])gh |(^|[^a-z])curl |import [a-z_]+' \
  ~/.claude/skills/"$SKILL" --exclude-dir=.git | sort -u
```

Account for **every** hit — each must have a runtime **detect→prompt→setup** path:

| Dependency the skill touches | What the SKILL.md must do at runtime |
|---|---|
| A file under `~/.claude/…` it reads/runs (script, snippet, rule) | detect it; if absent, offer to create it and write it (its source ships inside the SKILL.md or an asset so the agent has it) |
| A **hook** (`settings.json` / `UserPromptSubmit`) | detect it in `settings.json`; if absent, offer to merge it and do so (+ `chmod +x` any script) |
| A **credential / token / API key** | detect it; if absent, prompt the user for it and write the file with safe perms (never inline a value) |
| **Another skill** it depends on | detect it; if absent, offer to install it (fetch its SKILL.md) |
| A **tool / binary / package** | detect it (`command -v`, import check); if absent, offer to install it / give the one command — **and detect its own runtime prerequisite** (e.g. `gh` needs `git`; a Python lib needs Python) |
| An **external account / service** (GitHub, an API provider, a cloud project) | detect whether the user has one; if not, point to the signup/console URL — *a credential cannot exist without the account behind it* |
| A **remote resource the skill writes to** (a repo, bucket, table, channel) | detect whether it **exists yet**; if not, **create it** (or guide its creation) — never assume a URL/ID the user has no way to provide on a cold start |
| An **optional** feature (e.g. push-to-your-own-repo) | detect; if unset, state it's optional and offer to enable + do the setup; if declined, continue — but **never silently no-op** |

**Zero-state rule (applies to every published skill).** Audit each prerequisite against a user
who has **never used the underlying platform before** — not one who is already set up. For every
dependency, walk the chain to its true cold start and confirm the preflight handles each link:
*is the base tool installed → is its runtime prerequisite installed → does the user have the
account/service → is the specific remote resource created → is the credential provisioned?* A
preflight that asks for a repo URL, an API key, or a project ID **without** a path to create the
thing it identifies is **incomplete** — it strands a first-time user at the exact step they can't
do themselves. This is a blocking part of the audit, not a nicety.

`SETUP.md` is still written as a backup reference, but it is the **secondary**
mechanism — the skill prompting and doing the setup is the real one.

Do **not** proceed to staging until **every** dependency self-bootstraps
(detects + prompts + sets up at runtime). Blocking gate, like the safety scan.

---

## Step 3 — Decide the target repo

Default repo name = skill name; confirm or take the user's override. Check it:

```bash
gh repo view [GH_ACCOUNT]/<repo> >/dev/null 2>&1 && echo EXISTS || echo NEW
```

---

## Step 4 — Stage publishable content

Copy the skill's PUBLIC files only into a work dir.

- ALWAYS EXCLUDE: `observations.md`, `last-check.md`, `.git/`, and any
  operational/personal file.
- INCLUDE: `SKILL.md` and the assets the skill actually needs (templates,
  scripts, etc.).

```bash
WORK=$(mktemp -d)
rsync -a --exclude observations.md --exclude last-check.md --exclude .git \
  ~/.claude/skills/<skill>/ "$WORK"/
```

For skills with external WIRING (e.g. `best-practice-*`), also copy the required
companions so a user has everything, and document them in SETUP.md:
- `~/.claude/scripts/check-best-practice.sh` → `WORK/check-best-practice.sh`
- a `settings.snippet.json` containing just the `UserPromptSubmit` hook entry
  (extract it from `~/.claude/settings.json`).

---

## Step 5 — Write README.md, SETUP.md, CHANGELOG.md

**README.md** — model on the existing public skills (install one-liner):

```markdown
# <skill> — Claude Code skill
<one-line what it does>

## Install
\`\`\`bash
mkdir -p ~/.claude/skills/<skill> && curl -sf \
  https://raw.githubusercontent.com/[GH_ACCOUNT]/<repo>/main/SKILL.md \
  -o ~/.claude/skills/<skill>/SKILL.md
\`\`\`
Then see **SETUP.md** for any required credentials or wiring.
```

**SETUP.md** — THE key file: document every machine-specific dependency so a
user reproduces the exact result. Cover, as applicable:
- **Credential files** the skill reads (e.g. `~/.claude/github-token`) — what
  each is, how to create it, required scopes.
- **Hook wiring** — the exact `settings.json` `UserPromptSubmit` entry to add,
  where the script goes, and `chmod +x`.
- **CLAUDE.md rule** text that drives the skill, if any.
- **"Push to your own private dotfiles repo"** prerequisites (a `~/.claude` git
  repo + remote + token file) — explicitly *their* repo, not the author's.
- Tools / dependencies the skill calls.

**CHANGELOG.md** — append the new version with date + bullet notes.

---

## Step 6 — Create repo (if NEW), commit, push

```bash
cd "$WORK" && git init -q -b main && git add -A
git commit -qm "<message>"
```
- **NEW repo:**
  ```bash
  gh repo create [GH_ACCOUNT]/<repo> --public --source=. --remote=origin \
    --push --description "Claude Code skill: <one-line>"
  ```
- **EXISTING repo:**
  ```bash
  git remote add origin https://github.com/[GH_ACCOUNT]/<repo>.git
  git push -u --force-with-lease origin main   # publishing the synced content
  ```

---

## Step 7 — Tag + GitHub Release

Next semver: `v1.0.0` if none exists; bump **minor** for features, **patch** for
fixes. Check current: `gh release list -R [GH_ACCOUNT]/<repo>`.

```bash
gh release create vX.Y.Z -R [GH_ACCOUNT]/<repo> \
  --title "<skill> vX.Y.Z" \
  --notes "$(cat <<'NOTES'
<release notes — what changed this version.
For v1.0.0: "Initial public release." + a short summary of what the skill does.>
NOTES
)"
```

---

## Step 8 — Report

For each published skill print: **repo URL · release tag/URL · install one-liner**.

---

## Final Step — Write observation

Append a timestamped entry to `~/.claude/skills/git-commit-public/observations.md`:

```markdown
## [ISO 8601 timestamp]
[One sentence: which skill(s) published, repo + version, any scan blocks hit, any push issues]
```

If `observations.md` does not exist, create it with this frontmatter first:

```markdown
---
last-reviewed: 1970-01-01T00:00:00Z
---
```
