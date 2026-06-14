# Changelog

## v1.1.0 — 2026-06-14
Generalized **zero-state rule** added to the (blocking) self-bootstrapping audit + 3 dependency-table rows (tool runtime prereq, external account, remote resource to create). Step 0 now checks git and points first-timers to signup. META class so a skill's own scan regex isn't flagged as a leak.

## v1.0.0 — 2026-06-14
Initial public release.

- Publish skills from `~/.claude/skills/` to their own per-skill public GitHub repo.
- **Step 0 self-bootstrapping preflight:** detects the `gh` CLI, its auth status, and your account login (`gh api user`); prompts to install/authenticate what's missing.
- **Account detection at runtime** (`[GH_ACCOUNT]`) — no hardcoded GitHub account.
- Blocking **safety scan** (home paths, tokens/keys, emails, private-repo name) with a META class that recognises a skill's own detector regex as not-a-leak.
- Blocking **self-bootstrapping audit**: a published skill must detect + prompt for every prerequisite at runtime, with a security gate requiring an explicit warning + confirmation before any script download or hook wiring.
- Generates README/SETUP/CHANGELOG, creates the repo, pushes, and cuts a versioned GitHub release.
