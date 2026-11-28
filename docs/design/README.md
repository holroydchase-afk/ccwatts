# Studio design system (vendored copy)

ccwatts takes its design tokens and themes from
[holroydchase-afk/building-blocks `docs/design/`](https://github.com/holroydchase-afk/building-blocks/tree/main/docs/design),
the studio's shared base. The rules document still comes from Hearth until it moves there too.

| File | What it is | Source |
|---|---|---|
| `tokens.json` | Type, space, radius, target sizes and the Paper and fruit themes as JSON. | building-blocks |
| `themes.css` | The same themes as CSS custom properties (reference only; the playground inlines its own Paper values). | building-blocks |
| `STUDIO-CORE.md` | The rules. Section 2 (principles) binds every screen; changing a principle needs Chase's ask. | [hearth `docs/design/`](https://github.com/holroydchase-afk/hearth/tree/main/docs/design) |

- **Copied from:** building-blocks `97c425b` on 2026-11-28 (`tokens.json` and `themes.css`, byte for byte). `STUDIO-CORE.md` is unchanged from hearth `58fe9ad` (2026-11-22).
- **Refresh:** `git show <commit>:docs/design/tokens.json` and `themes.css` from a building-blocks clone, update the commit above and the hash in `packages/web/test/tokens-source.test.ts`, then check the playground still matches (`packages/web/test/design-system.test.ts`, DS-0..DS-9).
- **Don't edit these files here.** A change a block needs is an `intake` issue in building-blocks. The one local fork (dark surfaces, DARK-7) lives in `design-system.test.ts` and `template.html`, with an upstream intake still to file.
- The playground is a static page with no network requests, so nothing links these files at runtime.
