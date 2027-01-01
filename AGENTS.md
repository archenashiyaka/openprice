# OpenTick — Project Workflow (AGENTS.md)

This file tells any AI agent working on this project (DSH, AndroidHarness, or other) how to
collaborate across devices. Follow it on every session.

## Project

- OpenTick: a web/native charting app (Binance data). Working copy lives in this folder;
  the website is served from `docs/` (rebuild into `docs/` when you change engine/UI source).
- Upstream project: https://github.com/RitOnchain/opentick

## Sync repository (shared between devices)

- Remote name: `sync`
- URL: https://github.com/archenashiyaka/openprice.git
- Branch: `main`

This repo is PUBLIC. It must never contain secrets or private information.

## Rules for every agent, on every device

1. **Pull first.** Before editing anything, run `git pull sync main` so you start from the
   latest state made on the other device.
2. **Work in small, clear commits.** Stage only files relevant to your change;
   use one-line messages that say what changed and why.
3. **Push when done.** After finishing a task, run `git push sync main` so the other
   device receives your changes.
4. **Never edit the same file on two devices at the same time.** Finish and push on one
   device before starting the same file on the other.
5. **If a push is rejected** (the other device pushed first): `git pull sync main`, resolve
   conflicts, re-run tests, then push again.

## Privacy & secrets policy (public repo)

Do NOT commit any of the following:

- API keys, tokens, passwords, SSH keys, `.env` files, certificates.
- Personal information: real names, emails, phone numbers, addresses, account names.
- Device-specific private paths or data (e.g. `/sdcard/...` dumps, personal screenshots,
  private chat exports).
- Anything you would not want shown publicly on the internet.

Before every commit, check `git status` and `git diff --staged` for anything sensitive.
Put machine-local settings in ignored files (see `.gitignore`), not in tracked ones.

## Quick commands

```bash
git remote -v                 # list remotes
git pull sync main            # get latest from the other device
git status                    # see what changed
git add <files>               # stage your changes
git commit -m "message"       # commit
git push sync main            # share with the other device
```
