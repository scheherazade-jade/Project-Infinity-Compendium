---
type: reference
title: Editing rules
summary: "Rules for changing the vault: read before edit, targeted edits, no silent moves, verification, personal notes."
keywords:
  - editing rules
  - workflow
  - meta
  - vault rules
  - verification
pack: Project Infinity 0.1
pack_version: 0.0.53.2
verified: 2026-12-24
tags:
  - meta
  - workflow
---

# Editing rules

> [!abstract] In one line
> Rules for changing the vault: read before edit, targeted edits, no silent moves, verification, personal notes.

These are the rules for changing this vault. They exist because the vault has **no version control**: there is no commit to revert to and no diff to review. Obsidian's **File recovery** core plugin is enabled (`.obsidian/core-plugins.json`), so snapshots are the only undo — and they are not a substitute for not making the mistake.

**Read this before the first edit of a session.** The same rules are mirrored in `AGENTS.md` at the workspace root so an agent picks them up automatically.

## On this page

- [[#The rules]]
- [[#Personal notes]]
- [[#Pre-flight checklist]]
- [[#If two writers collide]]
- [[#The public mirror]]
- [[#Why these rules exist]]
- [[#Related]]

## The rules

1. **Read before you write.** Re-read the exact file in the same session before editing it. If its content differs from what you last read, **stop and reconcile** — another writer may have the vault open.
2. **Targeted edits only.** Anchor every change on a unique string. Whole-file writes are for **new** notes only; never rewrite an existing note wholesale.
3. **No silent moves, renames, deletions or merges.** Each needs an explicit request, and a move must update the folder tree in [[Vault map]] and every link **in the same change**.
4. **No vault-wide find-and-replace.** No mass retagging, no bulk renames, no "tidy up the frontmatter" passes. One note, one change.
5. **Scratch stays out.** Pack zips, probes and generated files live in the session's `$TMPDIR`, never inside the vault.
6. **Verify after every batch.** Wikilinks must resolve, external URLs must be well-formed, the folder tree in [[Vault map]] must match the folders, and the reply must list every file touched.
7. **One writer at a time.** If two sessions have the vault open, only one edits. The other reads and waits.
8. **Never touch `.obsidian/`.** Not the plugins list, not the workspace layout, not the appearance file.
9. **Correct, don't erase.** A wrong fact gets fixed in place with a dated **Correction** note or a revised Sourced callout. Do not delete the evidence of what was previously claimed.
10. **Label what is not sourced.** A claim carries a source, or the words **My inference**. Arithmetic on constants is inference, not measurement.
11. **Frontmatter is a contract.** `type`, `mod`, `block_id`, `world`, `pack_version`, `verified` — keep the existing keys and values; do not invent types or silently drop fields. Every note also carries `summary` (one sentence) and `keywords` (common names and search terms), and opens with a `> [!abstract] In one line` callout repeating the summary. A note with four or more `##` sections lists them under `## On this page` with `[[#Heading]]` links.
12. **Personal notes are explicit.** A personal note by Scheherazade or Eris is a callout reading `> [!note] Personal note — Scheherazade` or `> [!note] Personal note — Eris` (em dash before the name), placed next to what it concerns. It is not a pack fact, never carries a source, and is not rewritten or removed by anyone but its author. Personal notes are published with the public vault, so keep private details out.
13. **A disabled recipe means unobtainable.** If the pack removes or disables an item's recipe (for example in `remove_recipes.js`) or otherwise leaves no in-pack way to obtain it, treat the item or machine as **impossible to obtain in Project Infinity**. Do not present Creative mode, `/give`, admin commands, cheats, or editing the pack to restore a recipe as acquisition routes; state plainly that it is unobtainable and cite the removal evidence.
14. **Every monster report carries its loot table and the luck effect.** Any note or section that reports on a mob — hostile, neutral or boss — must state the loot it drops and how the `luck` attribute changes it. Give the loot table itself: every pool, its rolls and `bonus_rolls`, and every entry with its count, weight and chance condition (Looting, enchanted, random chance), plus any code-spawned or pack-added drops (LootJS and other global loot modifiers) labelled as such. Then state explicitly how luck affects it: name each entry with non-zero `quality` and any `bonus_rolls`, and say which way the odds move (or the formula); if the table uses neither, write **luck has no effect**. If the mob has no loot table, say so. Pack-added loot modifiers and code-spawned drops are not luck-weighted unless they read the attribute. Do not leave the luck line implicit.

## Personal notes

Scheherazade and Eris may add notes from their own play. They are always explicit and attributed:

```markdown
> [!note] Personal note — Scheherazade
> What you noticed, liked, or would do differently.
```

- Use the author's name — `Scheherazade` or `Eris` — never an unattributed personal note.
- Put the callout in the note it applies to, next to the thing it is about (or at the end of that section).
- A personal note is not a pack fact: do not add a source to it, label it **Sourced**, or fold it into a factual paragraph.
- Agents may add a personal note for an author only when that author asks; otherwise leave the author's notes untouched.
- The public distribution publishes these notes as written, so do not put private information in one.

## Pre-flight checklist

Before an edit:

- [ ] Re-read the target file in this session.
- [ ] The anchor string is unique (or the edit is a new note).
- [ ] The change is one note's worth, not a sweep.
- [ ] Any scratch output is under `$TMPDIR`.
- [ ] If the edit moves or renames anything, the links and [[Vault map]] are in the same batch.

After an edit:

- [ ] Wikilinks resolve and external links are well-formed.
- [ ] The folder tree in [[Vault map]] matches the folder layout.
- [ ] The changed files are listed in the reply.
- [ ] No file was created inside the vault as a by-product.

## If two writers collide

This happened on 2026-12-12: a parallel session created `Botania/Botanical Machinery/` and rewrote rows in `Sources.md` and `Home.md` while this one was editing the same files.

The procedure that worked:

1. **Stop** the edit you were about to make.
2. **Re-read** the file and work out what the other writer changed.
3. **Keep their content.** Add only what is missing; never restore your version over theirs.
4. **Re-anchor** your change on a fresh unique string and apply it.
5. **Say so in the reply** — name the collision and what was preserved.

If a whole section was replaced, reconcile in prose first; do not silently overwrite.

## The public mirror

The public GitHub repository <https://github.com/scheherazade-jade/Project-Infinity-Compendium> is a generated mirror of this vault and is never edited directly. Edit the canonical vault on Shizu, then republish with `/shizu-files/Deepseek/bin/publish-compendium`, which syncs the notes into the mirror checkout, commits and pushes. `README.md`, `LICENSE` (CC BY-SA 4.0) and `.github/FUNDING.yml` belong to the mirror only, and `.obsidian/` is not published. Every vault file is published, including the interactive `.html` multiblock renders in the mod folders; `publish-compendium` verifies that every vault file, HTML renders included, is tracked in the mirror and fails if one is missing. The mirror's history is a snapshot history — it is not an undo for an edit that was never published.

## Why these rules exist

- **No git on the canonical vault.** Unlike the Sound Scryer repository, the vault on Shizu has no history and no revert. The public GitHub mirror is generated from it and is not an editing surface.
- **Parallel sessions are real.** Obsidian, a second agent, or a person can all hold the same note open.
- **The vault is the deliverable.** A broken link or a clobbered section costs the owner more than the two minutes these checks take.
- **Sourced claims are the point.** An unsourced edit is indistinguishable from a mistake.

## Related

- [[Home]] — house style and the vault's structure
- [[Sources]] — where every claim's evidence lives
- [[01. Flowers|Flowers]] — an example of the filing rule in practice

Back to [[Home]].
