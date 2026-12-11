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
- [x] `bun test ./tests` and `bash scripts/ci.sh` are green: 360 tests, gate
      green on 2026-12-11.

**Notes (implementation):**

- Declarations are the artefact, so most of the file survives untouched: **11**
  `it`-blocks and **25** `expect(` calls before, **10** and **23** after. One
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
  vendors` scans every hex in `src/theme.ts` — all 30, including the four comment
  midpoints the neutrals were tuned against — and requires a step name on each
  line; its lower bound is derived (`themeRoles.length`), not a magic 11.
  `emits the roles and extras in @layer theme` no longer restates three pairs
  inline — it reads all 11 roles off `theme.roles`, so retuning a value stays the
  one-line edit `src/theme.ts` promises. `leaves the library palette untouched by
  the warm values` was reading `packages/layout/src/tokens.ts`, a file with no
  colour in it (the assertion was vacuous); it now reads the emitted `@layer base`
  from `siteCss()` — the library palette as shipped — and fails if any value
  `effectiveTokens(theme)` yields appears there, so the Theme cannot have retuned
  the library instead of overriding it.
- **Review fix:** the first draft of that last test compared against
  `colourRoles`' eleven role values, which is narrower than `palette` and still
  read no artefact while sitting in the built-site describe. It now reads the
  base layer, which is the same claim as the deleted five-hex check but over
  every shipped value. The local `dist/` read also became `siteCss()`.
- **Deleted, coverage moving to one owner:** `is the Theme astro.config.mjs hands
  to layoutTokens` asserted the config's *call shape*
  (`toContain('layoutTokens({ theme })')`), which any equivalent rewording of the
  config would break. The claim it stood for — the site actually applies this
  Theme — is measured on the artefact by the `dist/*.css` test in the same file:
  stop passing the theme and the emitted stylesheet no longer carries
  `--surface-canvas:light-dark(#f8f5ee,#1d1913)`.
- Verified: `bun test ./tests` (360 pass) and `bash scripts/ci.sh` green on
  2026-12-11. Before the gate, read-only checks confirmed every hex resolves to a
  step-named line, no site token value appears in the emitted base layer, and
  `generateCss({ theme })` emits all 11 roles and 4 extras in the theme layer.
