# Backlog archive

> Closed items from `BACKLOG.md`, newest first. A closed item moves here from the backlog.

- [x] **#8** Remove `writing/approval-brief.md` at the next release `#improvement` `#survey` *(2026-11-13)*
  The workstation no longer reads the file: from round `ws-documents` (glw907/workstation#237), writing for Geoff follows the workstation's `~/.claude/docs/voice/written-for-people.md`, and the workstation's copy sits unused until a release drops it. Remove `skills/survey/writing/approval-brief.md`, and with it the `SKILL.md` table row at line 40 and the pointer at `skills/survey/writing/commit-and-pr.md:32`, which would otherwise name a file that is gone.
  Done: removed on the branch that moves the release steps to `releasing.md`, with the row and the pointer.
- [x] **#2** Add a dangling-idiom scan to `tellgrader` and to any word-sweep method `#improvement` `#survey` `#initiative:docs-system` *(2026-10-24)*
  Scripted removal of "own" turned "no X of its own" into "no X of its" in the PR #137 sweep; a post-merge scan ("of" or "on", then "its" or "their", then punctuation or a function word) found 14 remnants. Pair it with #1's warning and build it into any future sweep's method (record 6).
  Record: `~/Projects/initiatives/docs-system/research/2026-10-22-extend-blueprints-batch-2-friction.md`
  Done: the workstation PR adds the `dangling-possessive` warning and the word-sweep method page; ticked here in Survey PR #4.
- [x] **#1** Add the empty "own" to the writing tells, with a deterministic check `#improvement` `#survey` *(2026-10-22)*
  A possessive followed by "own" that adds nothing reads as machine-written: "the plugin's own settings page" says no more than "the plugin's settings page". Geoff ruled it must be caught in all house writing. Add it to `writing-voice.md`'s tells and give `tellgrader` a warn-level lexical check for `'s own`. Keep it a warning, because "own" that marks a contrast ("the site declares its own role names, or uses the default pair") is fine.
  Batch 2: `tellgrader --register docs` exits 0 on both docs pages Geoff sent back for the empty "own" (record 7).
  Done: Survey PR #4 adds the tell (v1.3.0); the workstation PR adds the `empty-own` warning.
