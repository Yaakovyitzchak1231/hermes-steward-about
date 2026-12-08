# hermes-steward

**Gives a personal AI agent a working model of the person it serves.** A plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent). This repo is an overview only. The source is private (see below).

## What it does

- **A model of the owner:** standing files (how we work, preferences, hard rules), plus cards for people and groups, which the agent reads before acting. When sources conflict, a fixed precedence decides which one wins.
- **An owned list of open commitments** (`item_*` tools) with strict closing rules: an item closes only on evidence, never because time passed.
- **Follow-up discipline:** every follow-up has to say something new, waiting items get chased within 1 to 2 business days, and drafts sent in my name carry only asks I made.
- **Planned next:** sensors, upkeep jobs and an editor that decides what is worth a message.
- **Verified backups:** `ops/backup_profile.sh` takes dated, verified backups of an agent profile.

## Engineering

- 70 files, about 9,300 lines of Python
- 41 test files (`pytest -q`)
- Deploys only from a commit with green CI. A separate read-only verifier agent reviews the builder agent's work.

## Why the source is private

The code is built to be shared, but the plugin only makes sense next to the knowledge files it reads, and those are a detailed model of me: my family, my contacts and my working habits. The design spec and review trail live in a private folder with the same data. Happy to demo it live.
