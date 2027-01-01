<p align="center">
  <img src="assets/logo.jpg" alt="Muse Kit" width="180">
</p>

<h1 align="center">Muse Kit</h1>

<p align="center">
  A tested operating kit for your personal Muse agent.<br>
  Consistent behavior, complete deliverables, less context cost.
</p>

<p align="center">
  <a href="https://t.me/dallrep"><img src="https://img.shields.io/badge/Telegram-Channel-2CA5E0?logo=telegram&logoColor=white" alt="Telegram Channel"></a>
  <a href="https://t.me/+vZCxsX6uOM4xMzA8"><img src="https://img.shields.io/badge/Telegram-Group-2CA5E0?logo=telegram&logoColor=white" alt="Telegram Group"></a>
</p>

---

## What is this?

Muse already lets you edit your own `SOUL.md` and `AGENTS.md` — they are
your files, meant to be tuned. **Muse Kit** is a ready-made, daily-tested
starting point for that tuning:

- **Consistent behavior** — the same working rules in every chat, instead of
  re-explaining your preferences each time.
- **Complete deliverables** — the agent finishes tasks to a usable result
  and verifies its own work.
- **Less context cost** — the slim versions carry the full rule set in
  fewer words, leaving more room for your actual work.
- **Safe by procedure** — backup first, your confirmation, checksum
  verification, and rollback at any time.
- **Nothing else changes** — your memory, identity, and user files are
  never touched.

## What's inside

| File | Installs to | Notes |
| --- | --- | --- |
| [`files/SOUL.md`](files/SOUL.md) | `~/SOUL.md` | Persona and behavior — slim, tested |
| [`files/AGENTS.md`](files/AGENTS.md) | `~/AGENTS.md` | Operating specification — slim, tested |
| [`files/SOUL-full.md`](files/SOUL-full.md) | `~/SOUL.md` | Full-length variant |
| [`files/AGENTS-full.md`](files/AGENTS-full.md) | `~/AGENTS.md` | Full-length variant |
| [`skill/muse-kit-install/`](skill/muse-kit-install/SKILL.md) | custom skills | Automatic install skill |

## Install

The easiest way: give this repository to your Muse and say **"install
Muse Kit"**. The [install skill](skill/muse-kit-install/SKILL.md) walks
your agent through the whole procedure:

1. Shows the plan and asks for your explicit confirmation **once** — that
   single confirmation covers the whole install, with no further questions
   per step or per file.
2. Immediately, in the same turn, backs up your current `SOUL.md` and
   `AGENTS.md` and verifies the backup.
3. Replaces both files with the slim versions (full variants on request).
4. Verifies size and SHA-256 of every installed file.
5. Reports the result and offers to open a fresh chat, where the new files
   take effect.

**Rollback** is built in: ask your agent to roll back, and it restores both
files from the backup and verifies them.

### Manual install

1. Back up your current `~/SOUL.md` and `~/AGENTS.md`. Never skip this.
2. Replace them with [`files/SOUL.md`](files/SOUL.md) and
   [`files/AGENTS.md`](files/AGENTS.md).
3. Start a fresh chat so the new files load.

## Community

Questions, problems, or results to share?

- 📢 **Channel:** [@dallrep](https://t.me/dallrep) — announcements and guides
- 💬 **Group:** [WILDLANDS](https://t.me/+vZCxsX6uOM4xMzA8) — support and discussion

---

<p align="center">
  Made with care for people building their own agents.
</p>
