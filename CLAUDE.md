# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repo is

A near-empty placeholder repository for the **PopMonster (泡泡怪獸) official website** — 31 product pages (`泡泡怪獸官網 - 31 個商品頁面`).

At the time of writing, the repo contains only:
- `README.md` — a one-line description in Traditional Chinese
- `CLAUDE.md` — this file

There is **no source code, build system, or deployment configuration** in this repo.

## Likely purpose

This appears to be a stub or staging/reference repo. The actual PopMonster website code and deployment pipeline live in sibling repositories — see **Related Repos** below.

If you've been asked to work on the PopMonster site, you almost certainly want one of those repos, not this one.

## Working in this repo

Because the repo is essentially empty, treat any non-trivial change request with skepticism and confirm with the user which repo they actually mean. Reasonable additions here would be:

- A pointer/redirect README directing contributors to the active repos
- Project metadata (license, contributing guide) if this is intended to become the canonical "umbrella" repo
- Nothing else without explicit user direction

## Conventions

- Project language: Traditional Chinese (zh-TW)
- Product naming convention in sibling repos: `aXXX.html` (lowercase) in `popmonster-vip`, `AXXX.html` (uppercase) in `popmonster-website-deployment`

## Branch policy

Current working branch: `claude/add-claude-documentation-68Wrh`. Do not push to `main` without explicit instruction — the repo is currently a clean snapshot and any code added should go through review.

## Related Repos

Part of the PopMonster ecosystem under `milk790-code`:

| Repo | Role |
|---|---|
| **`Repository-name-popmonster-website-`** (this repo) | Placeholder / stub repo |
| `popmonster-vip` | Static site source + `social_distributor` Flask backend |
| `popmonster-website-deployment` | Deployment artifact (zip → GitHub Pages → popmonster.vip) |
| `customer-project-portal` | Full-stack SaaS portal with AI search; also serves PopMonster site at `/` |
| `popmonster-linebot` | LINE customer-service bot (Flask + OpenAI) |
