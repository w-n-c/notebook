# 06 — `recipes` Tests the Recipe Module

**What to build:** `tests/recipes.test.ts` holds **8** text assertions on
`src/styles/recipes.ts`. A recipe class is the artefact; the assertion should read
the exported recipe table rather than the file's text, and the rendered result
belongs to `e2e/recipes.spec.ts`.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [ ] No assertion reads `recipes.ts` as text; the assertions go through the
      exported table (or `dist/` CSS where the subject is the emitted rule).
- [ ] `bun test ./tests` and `bash scripts/ci.sh` are green.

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
  place a single test reads `siteCss()` and asserts the site emits exactly one
  `@layer utilities` block, that every recipe class is in it, and that every
  table declaration is in it — the declaration strings come from `RECIPES`
  whitespace-stripped, because the build minifies. The table↔CSS faithfulness is
  still pinned by the committed-file test (`recipes.css` must equal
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
