# Phase 16 writer brief: update your pages to Nowa 3.18.0

Read `_rewrite/P16-BRIEF.md` first (the user's request and constraints, where the code and release notes are), then
this file, then your rows in `_rewrite/p16/PLAN.md`. You own the pages listed for your group there; edit only those.

## What to do

For each row in your part of the plan, change your pages so a reader of 3.18.0 gets it right. The register rows it
points to (`_rewrite/p16/changes-*.md`) hold the facts and code refs; check anything you write in
`/home/user/nowa-3180` (labels exactly as the UI shows them, where things live, what happens).

Then read each of your pages top to bottom once against 3.18.0: any button, menu, panel, setting or flow the plan
missed and that is now wrong gets fixed too (note it in your log as "found while reading").

## The user's constraints, as rules

1. **Update, don't append.** When the page already covers the topic, rewrite that sentence, step, table row or
   section so it's true for 3.18.0. Don't add a "New in 3.18" note, a changelog-style list, or a second section
   about the same thing. Remove what no longer exists.
2. **Add only when there's no home.** A new feature gets a few sentences or a short section on the page where a reader
   would look for it, placed where it fits the page's flow. A new page only if the plan says so.
3. **Only what users need.** No bug fixes, version numbers, release dates or "now" / "new" / "improved" wording: the
   docs describe how Nowa works today, not how it changed. (Release history lives in What's new.)
4. **Keep pages short.** A page should end up about as long as before, or shorter where something was removed.
   Prefer one clear sentence over a paragraph, a table row over a section. Cut anything the change made redundant.
5. **Same voice.** Simple, confident, straightforward, concise, professional, slightly fun: match the sentences
   around your edit (`_rewrite/style-guide.md`, R1-R9 in `_rewrite/P14-BRIEF.md`). Written for people who build with
   Nowa AI and visual editing; developer-only details go to `docs/code/generated-code.md` (tell the orchestrator in your
   log; don't edit it unless it's your page).
6. **Structure stays simple.** Keep headings and anchors (`{#id}`) stable; links from other pages, the app and
   redirects point at them. If you rename a heading, keep its old anchor with an explicit `{#old-id}`. Don't move or
   rename pages.

## Media

- A screenshot or video from the release notes (`static/img/whats_new/`, `static/videos/whats-new/`) may go on your
  page where it shows a step better than words. Reference it in place (`/img/whats_new/...`); don't copy it. Video
  markup as in `README.md`; alt text in the page's style.
- An existing image on your page that now shows a screen that changed so much it misleads: if your text update makes
  it wrong, remove it or replace it with a release-notes image of the same thing; otherwise keep it and list it in your
  log under **Screenshots to retake** (page, image path, what's different now). Don't take new screenshots.

## Before you finish

- `python3 -I _rewrite/tools/site-checks.py` and `node scripts/check-videos.mjs` pass (from `/home/user/docs`).
- `python3 -I _rewrite/tools/audience-check.py <your pages>`: no new developer-only details on non-code pages.
- Don't run `yarn build`, don't commit.

Write `_rewrite/p16/write-<group>.md`: one row per plan row (done, how: updated / added / removed, page:line), the
things you found while reading, **Screenshots to retake**, anything for other groups' pages (exact text and place),
and open questions. End your final message with: pages changed, rows done, words added minus removed per page
(`git diff --word-diff=porcelain <page> | grep -c '^+'` and `'^-'`).
