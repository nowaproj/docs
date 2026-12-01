# Phase 16 final pass: cross-page items

Every page group is written and checked. This pass handles what crosses pages. Read `_rewrite/P16-BRIEF.md`,
`_rewrite/P16-WRITE.md` (the rules) and `_rewrite/p16/PLAN.md` (decisions) first. Check every fact in
`/home/user/nowa-3180`. See all phase 16 changes with `git -C /home/user/docs diff origin/main -- docs`.

## 1. Notes groups left for each other

Read every `_rewrite/p16/write-G*.md` and `_rewrite/p16/verify-G*.md`. Collect each item addressed to another group or
to the orchestrator ("For G..", "For other groups", "Routed", "needs a change", "should match"). For each: check whether
the target page already has it; if not, apply it (check it in the code first) or reject it with the reason. Product
issues (bugs in Nowa, not docs) are not page edits: list them for item 4.

## 2. Consistency across pages

- **Errors with "Exception: ".** Several groups dropped the prefix from quoted errors. It goes only where 3.18.0 shows
  the message without it (red error bar); an error printed straight on a screen keeps it. Check every quote that
  lost or kept the prefix: `account/project-settings.md`, `account/projects.md`, `code/packages.md`, `code/import.md`,
  `test/run.md`, `troubleshooting/index.md`, `integrations/firebase/auth.md`, and any other `git diff` shows.
- **External agent access.** Use the team's wording from `account/plans-and-usage.md` (open to a few accounts for now;
  email team@nowa.dev) consistently in `ai/external-agent.md`, `ai/index.md`, `reference/glossary.md`; the app shows
  **Connect External Agent** when the account has access (`external_agent_access.dart`).
- **Words:** "sidebar" (not "side bar") everywhere outside quotes; the side panel's name as 3.18.0 labels it
  (**Assistant** vs "AI Assistant": check `side_bar` code and make pages consistent, quoting the label where it's a
  label); "imported or cloned" for projects Nowa removes without deleting (`account/projects.md`, `code/local-projects.md`).
- **Router.** Navigator projects can't switch to GoRouter in 3.18.0 (`_rewrite/p16/verify-G05.md`). Every page must
  agree with `logic/router.md#switch-an-older-project-to-gorouter`: `design/screens.md`, `integrations/deep-links.md`,
  `code/generated-code.md`, `reference/glossary.md`, `get-started/editor-tour.md`. No link text promising a switch.
- **Play page links.** Link texts pointing to `test/instant-play.md` should fit its new title ("Play your app
  instantly") and sections (`#play-a-screen`, `#instant-play`, `#edit-while-it-plays`); change link text only where
  it now reads wrong.
- **No version talk** on user pages: no "since Nowa 3.5", "in Nowa 3.13", "now", "new" about how Nowa changed (code
  pages may name package versions).
- `test/problems.md:57`: the "from a source Nowa does not load" message is for a package hosted on a server other than
  pub.dev, not Git or path packages (`_rewrite/p16/verify-G09.md`).

## 3. Last read

For each page changed in phase 16, skim the whole diff once for repeated sentences, leftovers of the old UI next to
the new one, and links to removed anchors. Run `python3 -I _rewrite/tools/site-checks.py`,
`node scripts/check-videos.mjs` and `python3 -I _rewrite/tools/audience-check.py --summary`.

## 4. Write

`_rewrite/p16/final.md`: every item from 1 (applied / rejected, page:line), every change from 2 and 3, and a list of
**product issues** found in phase 16 (from all logs: what, where in the code, who hits it). Also
`_rewrite/p16/screenshots-to-retake.md`: one row per image from all logs (page, image, what's different, removed or
kept), deduplicated. Don't commit, don't run `yarn build`, never use `git stash`.
