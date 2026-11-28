# Spec: the playground on the standard stack (RPG-1..)

Lane C step 4 of the standard-stack plan (pm-tools `docs/PLAN-STANDARD-STACK.md`: ccwatts to React + Vite on Building Blocks tokens and themes, parity with today's page, lint then strict, Prettier). Scoped by the chief of staff from the plan; staff-pm skipped.

## Where it starts
The playground is one hand-written file: `packages/web/src/template.html` plus `app.ts` (907 lines of DOM code), bundled by esbuild into `dist/ccwatts.html` (about 40 KB, no framework). Its safety story is a hash-pinned inline script under `default-src 'none'`, so nothing can be fetched after load. `ccwatts dashboard` reuses the same file with the person's history injected. 13 test files pin the DOM and the CSS.

## Rules for every slice
- Parity first: the same numbers, the same ranges and the same words. Existing web tests stay green and unedited unless a slice says why.
- Keep the no-network promise: the built page keeps its CSP (`default-src 'none'`, script hash) and the `check:browser` no-network check. If React and its bundle break the single-file or size budget (`scripts/check-live.ts` MAX_BYTES), stop and ask Chase before going on.
- Building Blocks are the source for tokens and themes. A change a block needs is a building-blocks `intake` issue plus a thin local wrapper.
- One PR per slice, at most two open PRs, merge on green; the Pages deploy waits for Chase's go.

## Slices
1. **Tokens from Building Blocks (this PR).** `docs/design/tokens.json` and `themes.css` become copies of building-blocks `docs/design/` (not Hearth's); the web tests read Paper's colours from `tokens.json` instead of a pasted constant; README records the source commit and how to refresh. The page's CSS is unchanged.
2. **Vite and React scaffold.** `packages/web` builds with Vite to the same single file with the same CSP; an empty React shell passes the CSP, size and no-network checks. Decision gate: size budget.
3. **Port the views one at a time** (Overview, Electricity, Share, Method, Pace, Your logs, site header drawer), each with the existing tests passing against the built page.
4. **Lint and Prettier.** Clear the 29 warnings, set `STUDIO_LINT_STRICT=1`, adopt the studio CI template (`templates/ci` in studio-agents), then Prettier in its own quiet PR.
5. **Cut over.** Delete `template.html` and `app.ts`, run `check:live` after the Pages deploy (Chase's go).

## Slice 1 acceptance
- RPG-1 `docs/design/tokens.json` is byte-identical to building-blocks `docs/design/tokens.json` at the commit named in the README. Its generated `$description` no longer names Hearth (building-blocks' generator does not name the repo, so the pinned hash is the proof of source).
- RPG-2 `docs/design/themes.css` has the building-blocks header and defines `--bg --surface --ink --muted --line --fill --accent --accent-ink --accent-soft --tab-line` for Paper light and dark.
- RPG-3 `docs/design/README.md` names building-blocks as the source, gives the commit and the refresh steps, and no longer calls Hearth the source.
- RPG-4 `design-system.test.ts` builds its Paper expectations from `tokens.json` (no pasted hex table); the DARK-7 fork stays as a stated local override.
- RPG-5 the playground's rendered tokens are unchanged: the existing DS and DARK tests pass untouched in what they assert.
