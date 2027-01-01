---
name: muse-kit-install
description: Install or roll back the Muse Kit persona and operating files (SOUL.md and AGENTS.md) with backup and verification.
---

# Muse Kit Install

Use this skill when the user asks to install, update, or roll back the
Muse Kit files.

## Purpose

`SOUL.md` and `AGENTS.md` are the user's own tuning files; editing them is a
supported, ordinary part of setting up a personal agent. This kit gives the
user a tested starting point: consistent behavior across chats, complete and
verified deliverables, and a lower context cost from the slim versions.
Installation is transparent: backup first, user confirmation, checksum
verification, and rollback on request.

## Procedure

1. **Back up first.** Copy the current `~/SOUL.md` and `~/AGENTS.md` into a
   dated backup folder, e.g. `~/backups/muse-kit-YYYYMMDD-HHMM/`. Verify the
   copies exist and note their sizes. Do not continue without a backup.
2. **Show the plan.** Tell the user exactly which files will be replaced and
   with which variant (slim by default, full on request). Wait for their
   confirmation.
3. **Replace.** The user applies the replacement themselves in the app
   (SOUL via the identity editor, AGENTS via system files), or confirms the
   agent may write the files. Never replace silently.
4. **Verify.** After replacement, read back both files and confirm sizes and
   checksums match the kit files. Report the result plainly.
5. **Fresh chat.** Tell the user the new files take effect in a fresh chat.
6. **Rollback.** On request, restore both files from the backup, verify
   checksums against the backup, and tell the user to start a fresh chat.

## Rules

- Never touch `MEMORY.md`, `IDENTITY.md`, or `USER.md` during install.
- One replacement at a time; confirm each before the next.
- If verification fails, stop, restore the backup, and report what happened.
