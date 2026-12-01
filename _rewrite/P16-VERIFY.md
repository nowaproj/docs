# Phase 16 verifier brief: check a group's 3.18.0 updates

You check one writer group you didn't write. Read `_rewrite/P16-BRIEF.md`, `_rewrite/P16-WRITE.md`, the group's rows in
`_rewrite/p16/PLAN.md` and its log `_rewrite/p16/write-<group>.md`. See the changes with
`git -C /home/user/docs diff origin/main -- <the group's pages>` (work-in-progress commits already hold some edits, so always diff against `origin/main`; other groups edit other pages at the same time).

## Check

1. **Every changed line is true in 3.18.0.** Labels, places, steps and behaviour match `/home/user/nowa-3180` (grep
   the labels; read the widget that shows them). Anything you can't confirm in the code comes out or gets hedged.
2. **Nothing the plan asked for is missing.** Every UPDATE and ADD row for the group is done. Then read each page
   top to bottom against 3.18.0 and catch what the plan and the writer missed (renamed buttons, moved settings,
   removed features, changed defaults). The labels list in `P16-BRIEF.md` is a good checklist.
3. **The user's constraints.** Updated in place, not appended; nothing about bug fixes, versions or "now/new"; no
   duplicate sections; the page didn't grow without need (compare word counts with `origin/main`); the voice matches
   the page; non-code pages stay free of developer details (`_rewrite/tools/audience-check.py`).
4. **Links and anchors.** Old anchors kept; links resolve; media paths exist; videos pass
   `node scripts/check-videos.mjs`; `python3 -I _rewrite/tools/site-checks.py` passes.

Fix what you find directly on the group's pages. Write `_rewrite/p16/verify-<group>.md`: what you checked, every change
you made (`+` added, `−` removed, `~` changed) with the reason and code ref, what you couldn't confirm, and open
questions. Don't run `yarn build`, don't commit. End your final message with the number of fixes per page.
