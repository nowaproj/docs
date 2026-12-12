# Phase 16 capture, part 2: the screenshots that need an account

Read `_rewrite/P16-CAPTURE.md` first: the house rules (look, size, highlight, demo content, where files go, alt text,
updating `_rewrite/p16/screenshots-to-retake.md`) all apply. This part covers the rows that are **not** marked
**retaken** there: they need a signed-in account, and some need the desktop app or a connected service.

## The account

- The user's test account is in two environment variables: `NOWA_EMAIL` and `NOWA_DESIGNER_PASSWORD`. Read them only
  inside your scripts (`process.env.NOWA_EMAIL`). **Never print, log, echo, screenshot or write their values**
  anywhere: not in the repo, not in logs, not in a commit, not in your report.
- The setup agent signs in once and saves the browser session to
  `/tmp/claude-0/-home-user/9057e385-ad67-5a58-8715-2a4aa0e20670/scratchpad/p16/auth/` (folder mode 700, files 600).
  Capture agents reuse it with Playwright's `storageState` (plus IndexedDB if the app keeps its session there). Never
  copy it into the repo.
- Work in the web app at https://app.nowa.dev (status bar `v3.18.0`). Use the Linux desktop app only for rows that
  need it (local projects, Local setup, devices); download it from the dashboard's **Download Desktop App** dialog
  or nowa.dev, keep it in the scratch folder, and run it under a virtual display (`Xvfb`) if one is available.
- Make your own demo project in the account (the coffee shop look from part 1). Don't open, change or delete
  projects you didn't create. Don't change account settings, plans, billing, organizations or members; don't buy,
  invite, deploy to stores, connect a custom domain or delete anything that isn't yours.
- **Nowa AI:** the user allowed the few requests the rows need (Design-run results, one Agent request for a
  checkpoint). Keep it to those: at most 3 requests in total across all capture agents, short prompts.

## Privacy (the docs repo is public)

Signed in, the screen shows the account's email, name and avatar. Crop them out or cover them with a solid box in
every image and every video frame. The same for project IDs in URLs, Supabase project refs, keys and tokens. Look at
every image and frame before you embed it.

## What can't be done here

- A row that needs a connected service the account doesn't have (Firebase, Supabase, GitHub, Figma, Stripe): skip
  it with the reason, unless the setup agent found that service already connected. Don't connect services with any
  other credentials you find in the environment.
- A row that needs a real phone or an emulator: skip it.

Each skipped row stays on the list with its reason. Log your work in `_rewrite/p16/capture-<you>.md` as in part 1.
Don't commit, don't run `yarn build`, never use `git stash`.
