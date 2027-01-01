# Muse Kit

A ready-to-use operating kit for a personal Muse agent: a persona file
(`SOUL.md`) and an operating specification (`AGENTS.md`), tuned and tested
in daily use.

## What's inside

| File | Goes to | Notes |
| --- | --- | --- |
| `files/SOUL.md` | `~/SOUL.md` | Persona and behavior, slim tested version |
| `files/AGENTS.md` | `~/AGENTS.md` | Operating specification, slim tested version |
| `files/SOUL-full.md` | `~/SOUL.md` | Full-length variant |
| `files/AGENTS-full.md` | `~/AGENTS.md` | Full-length variant |
| `skill/muse-kit-install/` | custom skills | Install skill: backup, replace, verify, roll back |

## Install

1. Back up your current `SOUL.md` and `AGENTS.md` first. Never skip this.
2. Replace them with the slim versions from `files/` (recommended), or the
   full variants if you prefer.
3. Start a fresh chat so the new files load.
4. To roll back, restore your backup and start a fresh chat again.

The install skill in `skill/muse-kit-install/SKILL.md` walks an agent through
the same steps with verification at each stage.

## Why install this?

Muse already lets you edit your own `SOUL.md` and `AGENTS.md` — they are
your files, meant to be tuned. This kit is a tested starting point for that
tuning:

- **Consistent behavior:** the same working rules in every chat, instead of
  re-explaining preferences each time.
- **Less context cost:** the slim versions carry the full rule set in fewer
  words, leaving more room for your actual work.
- **Complete deliverables:** the agent is instructed to finish tasks to a
  usable result and verify its own work.
- **Safe by procedure:** installation always starts with a backup, needs
  your confirmation, verifies checksums, and can roll back at any time.
- **Nothing else changes:** your memory, identity, and user files are never
  touched.

## Notes

- The slim versions keep every rule of the full ones in shorter sentences,
  so they cost less context in every chat.
- Your memory, identity and user files are not touched by this kit.

## Support

Questions or problems with the kit? Join the Telegram channel:
[@dallrep](https://t.me/dallrep)
