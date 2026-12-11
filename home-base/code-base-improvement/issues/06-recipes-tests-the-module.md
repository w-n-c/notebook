# 06 — `recipes` Tests the Recipe Module

**What to build:** `tests/recipes.test.ts` holds **8** text assertions on
`src/styles/recipes.ts`. A recipe class is the artefact; the assertion should read
the exported recipe table rather than the file's text, and the rendered result
belongs to `e2e/recipes.spec.ts`.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [x] No assertion reads `recipes.ts` as text; the assertions go through the
      exported table (or `dist/` CSS where the subject is the emitted rule).
- [x] `bun test ./tests` and `bash scripts/ci.sh` are green: 360 tests, gate
      green on 2026-12-11.

**Notes (implementation):**

- Status set after the rewrite; nothing under `src/`, `scripts/` or `dist/` was
  touched. `src/styles/recipes.ts` exports everything the test needs
  (`RECIPES`, `recipeClasses`, both generators), so no source change was due.
- **Rewritten as module tests:** the three literal checks (no hex/`rgb(`,
  no raw `px`, no `--site-*`) now walk the `RECIPES` table — via the existing
  `SHARED_DECLARATIONS` — instead of regexing `generateRecipesCss()`'s text, one
  assertion per declaration (8 declarations, 24 assertions). The name test also
  asserts the shape its own title claims: `/^[a-z][a-z0-9-]*$/`.
- **Re-pointed at the artefact:** the five hardcoded CSS strings
  (`.text-muted { color: var(--text-muted); }` and friends) are gone. In their
  place one test reads `siteCss()`, splits the single `@layer utilities` block
  into rules, and for each recipe's resting rule and each of its `states` finds
  the rule with that selector and requires *its own* declarations in that rule's
  body. The declaration strings come from `RECIPES`, whitespace-stripped because
  the build minifies. Pairing selector to declarations is what the fixed strings
  carried — containment anywhere in the layer would let `.text-strong` ship
  `text-accent`'s colour and still pass. The table↔CSS faithfulness is also
  pinned by the committed-file test (`recipes.css` must equal
  `generateRecipesCss()`), which reads a stylesheet whose bytes *are* the
  artefact.
- **Rendered result:** unchanged and untouched — computed ink, hover underline
  with the library's `0.25em` offset, and the focus ring through the composite
  tokens are all measured in `e2e/recipes.spec.ts`. Nothing was deleted, so no
  e2e spec had to grow.
- Added `beforeAll(ensureBuilt)` to the manifest suite, the same pattern
  `tests/site-theme.test.ts` uses: `siteCss()` is a `dist/` read and CI runs the
  suite before the build step.
- Counts: **17** assertion sites before, **16** after; at runtime **22** →
  **58**, the growth being the two table walks (8 declarations, 6 classes) that
  replaced the fixed strings.
- **Review fix:** the first draft asserted containment only ("every class and
  every declaration appears in the layer"), which lost the pairing. It now
  resolves each recipe rule by selector and checks that rule's own declarations —
  7 rules, 15 assertions.
