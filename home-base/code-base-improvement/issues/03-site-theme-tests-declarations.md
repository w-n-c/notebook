# 03 — `site-theme` Tests the Theme's Declarations

**What to build:** `tests/site-theme.test.ts` holds **11** text assertions on
`src/theme.ts` and the colour-role table. These are the closest to legitimate: a
declaration *is* the artefact. Check each one against ticket #01's standard and
move anything that asserts on a call or a shape rather than a declaration.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [x] Every assertion is classified; the ones that assert on behaviour rather than
      a declaration are rewritten against the exported value or deleted where the
      colour-role guardrail (`color-role-single-source`) already covers them.
- [ ] `bun test ./tests` and `bash scripts/ci.sh` are green — left to the
      coordinator: this ticket was worked in a shared worktree, so no command that
      rebuilds `dist/` was run.

**Notes (implementation):**

- Declarations are the artefact, so most of the file survives untouched: **11**
  `it`-blocks and **25** `expect(` calls before, **10** and **22** after. One
  block was deleted, three were rewritten; nothing was deleted for a guardrail
  (`color-role-single-source` catches a second *list of role names* in non-test
  code, and this file asserts the one table, so it covers none of these claims).
- **Kept, artefact (declarations and their emitted CSS):** the ADR pair check, the
  four-extras check (`extraTokenName`), the gates-as-data check, the house rule,
  the contrast gate (`assertThemeContrast`), the built `@layer` order and warm
  declarations in `dist/*.css`, and the no-hex-literal scan of `src/`. That last
  one is a lint whose subject *is* the source text it polices — a literal's
  absence — not text standing in for behaviour, and no guardrail rule covers it.
- **Rewritten against the exported value:** `names the step beside every hex it
  vendors` now looks up each of the 26 hexes `theme.roles`/`theme.extras` export;
  it used to iterate every hex-looking line of `src/theme.ts` and pass on a count
  of 15. `emits the roles and extras in @layer theme` no longer restates three
  pairs inline — it reads all 11 roles off `theme.roles`, so retuning a value
  stays the one-line edit `src/theme.ts` promises. `leaves the library palette
  untouched by the warm values` was reading `packages/layout/src/tokens.ts`, a
  file with no colour in it (the assertion was vacuous); it now compares every
  value `effectiveTokens(theme)` yields against `colourRoles`'s exported values.
- **Deleted, coverage moving to one owner:** `is the Theme astro.config.mjs hands
  to layoutTokens` asserted the config's *call shape*
  (`toContain('layoutTokens({ theme })')`), which any equivalent rewording of the
  config would break. The claim it stood for — the site actually applies this
  Theme — is measured on the artefact by the `dist/*.css` test in the same file:
  stop passing the theme and the emitted stylesheet no longer carries
  `--surface-canvas:light-dark(#f8f5ee,#1d1913)`.
- Verified read-only (no `bun test`, no build, to avoid racing the other agents in
  the shared worktree): the 26 hexes all resolve to a step-named line, no site
  token value collides with a library role value, and `generateCss({ theme })`
  emits all 11 roles and 4 extras in the theme layer. The full gate is the
  coordinator's to run.
