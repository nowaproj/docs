# Phase 16 capture log, part 2: C5 (ranks 5, 10, 19, 43, 44, 54, 60, plus two 3.18.1 retakes)

Captured signed in at https://app.nowa.dev. **The web app is 3.18.1 now** (dashboard **v3.18.1**, status bar
**v3.18.1-96**), not 3.18.0. I reported it before capturing; the orchestrator said to go ahead, since 3.18.1 changes
nothing in the screens these rows show (checked in the source: the Supabase tab, the Stripe settings and the update
card are the same as 3.18.0; the chat gained **Connect your AI agent** in an empty chat, and a new chat on open). The
version is cropped out of every image below.

Headless Chromium 1600x1000 at 2x (the setup agent's sign-in helper), scaled to at most 1600 px wide; narrow crops stay
at 2x. Highlights are the house overlay (`#F7A93A`, 3 px, 8 px radius, soft glow). PNGs are written with `-strip` and no
text or date chunks.

**Scratchpad loss.** Part-way through, another agent deleted most of `/tmp`, including the scratchpad. My browser was
already signed in, so I saved its session to `scratchpad/p16/auth/state.json` and rewrote
`scratchpad/p16/auth/open-signed-in.cjs` from the setup agent's version (folder 700, files 600; no values printed).

_(rows below; in progress)_
