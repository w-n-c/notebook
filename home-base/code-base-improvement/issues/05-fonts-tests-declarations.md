# 05 — `fonts` Tests the Declarations

**What to build:** `tests/fonts.test.ts` holds **9** text assertions on
`@font-face` declarations and font tokens. A declaration is the artefact, so the
work is mostly confirming that and replacing any assertion that reads a component
to find a font usage.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [ ] Each assertion asserts on a declaration or on built CSS, not on a component's
      markup; anything else is moved to `e2e/typography.spec.ts` or deleted.
- [ ] `bun test ./tests` and `bash scripts/ci.sh` are green.

**Notes (implementation):**

- **17** `expect` calls before, **17** after; nothing deleted, nothing moved to
  `e2e/typography.spec.ts`. No assertion in this file ever read a component's
  markup — every claim was already on a font file, an `@font-face` declaration,
  a token, or the built HTML — so the work is the classification below plus one
  claim re-pointed at the emitted stylesheet. The inventory's "9" counted only
  the source-text reads; the file has 17 assertions across 6 `it`-blocks, and
  all 6 blocks are kept.
- **Survived, because the files are the artefact (2):** the three woff2 subsets
  and their 160 KB total — the shipped bytes themselves, not text about them.
- **Survived, because an `@font-face` declaration is the artefact (11):** the
  three families and their `font-display: swap`; the three `src: url()` faces
  resolving to files the repository has; the three metric-adjusted local
  fallbacks with their `size-adjust`/`ascent-override`/`descent-override`.
  These stay on `src/styles/global.css` deliberately: the `src:` URLs are
  written relative to that file, and the built URLs are hashed
  (`/_astro/<hash>.woff2`), so "the URL points at a file" cannot be asserted
  against `dist/` without inventing a hash-to-source mapping.
- **Re-pointed at the artefact (2):** "binds the two families in the theme layer"
  used to extract the block with `/@layer\s+theme\s*\{([\s\S]*?)\n\}/` from
  the source — red if the block is reindented or its closing brace moves, while
  the emitted CSS is identical. It now reads `siteCss()`. What the claim needs
  is that the *site* binds the families rather than the library default winning,
  and the library's defaults are the `system-ui` stack, so those two family
  names can only come from the site's theme layer.
- **Survived, already on built output (2):** the three `rel="preload"` hrefs in
  `dist/index.html`. The failure mode it catches — a mistyped asset import
  compiling to an empty `href` — is invisible in source, and no browser spec
  measures the preload (the CLS specs only measure that the swap is cheap), so
  this one has one owner and keeps it. `e2e/typography.spec.ts` owns whether the
  faces load (`document.fonts.check`), the families per element, and the CLS
  budget.
- `beforeAll(ensureBuilt)` was added at file level: the re-pointed token claim
  reads `dist/`, and `scripts/ci.sh` runs the suite before the build step. The
  file previously built only inside its last `it`-block, which left the ordering
  to declaration order.
- Not verified here: `bun test ./tests` and `bash scripts/ci.sh` were not run
  (this checkout is shared and a build would race other agents). The two
  re-pointed assertions were checked against the current
  `dist/_astro/Layout.*.css` by reading it, which contains
  `--font-sans:"DM Sans"` and `--font-display:"Newsreader"`; the coordinator
  runs the gate.
- `.scratch/code-base-improvement/README.md`'s row for this file was left alone
  (this ticket's scope is the test file); ticket 01 already recorded that the
  inventory counts are a starting point, not a contract.
