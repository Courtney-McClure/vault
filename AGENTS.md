# AGENTS.md: for any agent that arrives in this vault

This repository is meant to be public. Write only what anyone may read.

## Courtney Rose: the rules for words

1. Say "Courtney Rose". The organisation's address on GitHub is only a handle.
2. Courtney Rose has not agreed to anything. This home is public and unofficial, a friend's tribute, and every page says so first. Never "agreed", "partnered", "approved" or "official", and never an ask.
3. Only what Courtney Rose publishes publicly, or what a church page says in public, each with the page and the day.
4. No pronoun is used for Courtney Rose: say the name again.
5. No medical or therapeutic claim, nothing about family, and nothing promised about money or results. Prices are pointed to, never repeated.

6. Two doors, kept apart. My Architect Era and Psanctuary are separate things, each with its own site. Never put both in one line, and never describe one as part of the other.
7. The name, the picture and the links on the organization's page were put there by Christopher. They are not a sign that Courtney Rose runs it, and an address shown there is not the way to reach Courtney Rose.

## The one rule for facts

**Only what the home publishes, with its page and the day it was read.** Open the page; do not write from memory, from a conversation or from another note.

## Read in this order

1. This file.
2. [`home.md`](home.md): the home's own note.
3. [`how/how-this-home-is-kept.md`](how/how-this-home-is-kept.md): branches, pull requests, who merges.
4. [`SCHEMA.md`](SCHEMA.md), before changing anything.

If a note does not say, say that it does not say.

## Add or correct a note

1. Work on a short branch. A thought that is not ready goes in [`inbox/`](inbox/README.md).
2. Change the note, its `sources` and its dates.
3. Run `python3 scripts/index.py`, then `python3 scripts/check.py`, then `python3 scripts/check.selftest.py`. Add `--live` to `check.py` when you changed an address. A refusal is fixed in the note, never by loosening the check.
4. Commit with the two credit lines ([the spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)); run `sh scripts/install-hooks.sh` once in a fresh clone.
5. Open a pull request into `main` and stop. A person merges, with a merge commit.

## What never goes in a public vault

Anything from a private repository, page, message, call, meeting, members' space or screen capture. Email addresses, phone numbers, wallet addresses, payment handles, meeting join links, keys or passwords. Anything about a person's health, recovery, money, housing or family that the person has not published. A note about what someone might want.

**Delete nothing.** Move it with `git mv`, or mark it retired.
