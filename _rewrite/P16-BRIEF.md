# Phase 16: bring the docs up to date with Nowa 3.18.0

## The request (verbatim, condensed)

> After our last update for the docs, we released multiple versions that changed or introduced new things, so the
> docs are slightly out of date. Some of those updates went into What's new and the changelog and some didn't. Find out
> everything that changed in the product since our last documentation update, then update the docs.
>
> - Keep the overall structure simple, clear and well organized.
> - Only include what the user would care to know: no bug fixes or very small changes they don't need, but anything
>   they should be informed about.
> - If what you want to add is already in the docs but out of date, update it instead of adding. Prefer updating the
>   outdated parts over adding new parts; only add when the topic isn't in the docs. Keep the docs short but with all
>   the key info, not large and hard to digest or navigate.
> - Keep the language of the existing docs: simple, confident, straightforward, concise, professional, slightly fun.

## Where things are

- **The docs** (`/home/user/docs`, branch `docs-rewrite`) describe **Nowa 3.13.0**. The last docs update was PR #21
  (13 Oct 2026). Since then only What's new pages (`whats-new/*.md`), the changelog (`docs/new/change-log.md`) and a
  few small edits landed.
- **Nowa 3.13.0** code: `/home/user/nowa-3130` (`3cb32031c`). **Nowa 3.18.0** code (live on app.nowa.dev,
  `3.18.0+95`): `/home/user/nowa-3180` (`e649485ea`). Read-only: never edit or commit in either.
- **Release ranges** in `nowaproj/nowa` (first-parent merges into `master`):

  | Release | Range | Release PRs |
  |---|---|---|
  | 3.14.0 | `3cb32031c..a42a8dbd8` | #3575 |
  | 3.14.1 | `a42a8dbd8..d5c05d6d9` | #3631 |
  | 3.15.0 | `d5c05d6d9..f95e06c13` | #3710 |
  | 3.16.0-3.16.4 | `f95e06c13..3c9e70cd0` | #3722, #3724, #3729, #3731, #3737, #3752 |
  | 3.17.0-3.17.4 | `3c9e70cd0..4f66b69d3` | #3778, #3781, #3786, #3788, #3791, #3807 |
  | 3.18.0 | `4f66b69d3..e649485ea` | #3810, #3819 |

  Run git in `/home/user/nowa` (`git log`, `git show`, `git diff <range>`). PR titles and descriptions:
  `gh api repos/nowaproj/nowa/pulls/<n> --jq '.title,.body'`; the PRs a release PR brings in:
  `git log --merges --format='%s' <range>` then read each. `nowaproj/nowa_server` is not reachable from this session:
  server-side changes (AI models, credits, plans) are known only through the changelog and What's new.
- **What the team already wrote:** `docs/new/change-log.md` (sections 3.14.0 to 3.18.0) and `whats-new/2026-10-13-3-14.md`
  to `whats-new/2026-11-23-3-18.md`. Useful, but not complete and not always exact: check every claim in the 3.18.0
  code. Their screenshots and videos (`static/img/whats_new/`, `static/videos/whats-new/`) show 3.14+ screens and can
  be reused on doc pages.
- **Labels the docs still name that 3.18.0 no longer has:**
  `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/gone-labels.tsv` (page, line, label;
  74 rows, a few false positives).
- **House rules for doc pages:** `_rewrite/style-guide.md` and rules R1-R9 in `_rewrite/P14-BRIEF.md` (written for
  people who build with Nowa AI and visual editing, not developers; developer details go on
  `docs/code/generated-code.md`; no-code path first; warm, clear, no filler). Sidebar: `sidebars.js`.

## Step 1: the change register (inventory agents)

You own one release range. Find **every change a user can notice** between the start and the end of your range,
then record its **state in 3.18.0** (a later release may have changed it again: say so and describe the final state).

1. Read your range's changelog sections and What's new pages.
2. Read your release PRs and every PR they bring in (titles, descriptions), and skim the commits in between. Look
   for user-visible changes the changelog doesn't mention: new or renamed buttons, menus, panels, settings,
   dialogs, shortcuts, defaults, limits, removed features, changed flows. `git diff <range> -- '*.dart'` filtered to
   string literals is a quick way to spot new and removed UI text.
3. For each change, check it in `/home/user/nowa-3180` (exact labels, where it lives, what happens) and note the
   file:line.
4. Find where the docs cover that topic today: `grep -rn` in `/home/user/docs/docs` (skip `docs/new/`,
   `docs/legacy/`). Decide the docs impact:
   - **UPDATE** `page#section`: the docs describe it and are now wrong or incomplete. Say exactly what is out of date.
   - **ADD** `page#section`: a new thing users should know and the docs have no place for it yet. Name the existing
     page and section where it fits best. Propose a new page only for a whole new feature area that fits nowhere.
   - **NONE**: a bug fix, a tiny change users don't need to know, or invisible (refactor, CI, tests, logging). Say
     which.

Write `_rewrite/p16/changes-<range-id>.md` with one table:

`| # | version | change, in user terms | type | 3.18.0 ref | docs impact | details for the writer |`

- `type`: NEW, CHANGED, REMOVED, FIX, MINOR, INVISIBLE.
- `details for the writer`: the exact labels, steps and facts a writer needs, so they don't have to redo your
  research. For CHANGED and REMOVED, the old docs text that is now wrong (page:line).
- Group trivial fixes into one row per area ("12 Circuit fixes", NONE); don't list them one by one.

End the file with **Not in the changelog**: the user-visible changes you found that the changelog doesn't mention.
Don't edit any doc page in this step. Don't commit. Finish with the counts: rows by type, and how many need
UPDATE or ADD.
