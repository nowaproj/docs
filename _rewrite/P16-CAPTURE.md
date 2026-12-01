# Phase 16 capture brief: retake the screenshots that need no account

`_rewrite/p16/screenshots-to-retake.md` lists 67 images that show the old UI or were taken off pages. Retake every row
whose **Capture** column says **Playground** (signed out at https://app.nowa.dev/playground, no account) and that is
in your folders (see the end). Rows that need an account or the desktop app: skip them; they stay on the list for the
team.

## How

- **Tools:** Playwright with the pre-installed Chromium (`PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`; never run
  `playwright install`). The release-notes skill has helper scripts and tips:
  `.claude/skills/whats-new-release/references/visuals.md` and `scripts/` (read the "What to show" and screenshot
  parts). Keep scratch scripts and raw captures in
  `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/capture-<you>/`, never in the repo.
- **Version:** the status bar must show `v3.18.0`. If it shows something else, stop and report.
- **Look:** the app's default theme, a viewport of 1600x1000 (device scale factor 2 is fine, then scale down), cropped
  to what the step needs. At most 1600 px wide. Highlight the thing the step names with an orange (`#F7A93A`) rounded
  outline, as the existing doc images do (`_rewrite/CAPTURE.md` describes the house rules; the skill's `annotate.cjs`
  can draw it). One highlight per image unless the row asks for more.
- **Content:** build small, believable demo content in the playground (the coffee shop look from the release notes
  works: "What are you craving today?", Caramel Latte, Iced Matcha). Nothing private; no error toasts or "Could not
  open the last chat" in frame (crop or dismiss).
- **Nowa AI:** signed out, the chat can't run a request. For rows that need an AI result, skip them (they stay on the
  list).

## Put it on the page

- Save as PNG at the row's image path (overwrite the old file when the row has one; for *new* rows use
  `/img/docs/<section>/<section>-<page>-<n>.png` with the next free number).
- Embed or re-add it where the row says, with alt text that describes exactly what the new image shows and what's
  highlighted, in the page's alt-text style. Where a `{/* CAPTURE: ... */}` placeholder marks the spot, replace it.
- Update the row in `screenshots-to-retake.md`: status **retaken** (or **skipped** with the reason).
- `python3 -I _rewrite/tools/site-checks.py` and `node scripts/check-videos.mjs` must pass. Don't run `yarn build`,
  don't commit, never use `git stash`. Edit only the pages your rows name.

Write `_rewrite/p16/capture-<you>.md`: each row, what you captured (file, size), where it's embedded, or why skipped.
Finish with the counts: retaken, skipped.

## Who does what

| Agent | Rows (Capture = Playground) whose page is in |
|---|---|
| C1 | `get-started/`, `design/`, `guides/`, `ai/`, `index.md` |
| C2 | `test/`, `logic/`, `code/`, `integrations/`, `reference/`, `account/`, `publish/`, `troubleshooting/` |
