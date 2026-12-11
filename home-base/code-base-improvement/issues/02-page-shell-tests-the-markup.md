# 02 — `page-shell` Tests the Shell's Markup

**What to build:** `tests/page-shell.test.ts` holds **14** text assertions, mostly
on `Layout.astro` and the shell Region's markup. Apply ticket #01's standard: keep
what *is* the artefact (an inline script's bytes, a declaration the browser needs),
move what stands in for behaviour onto the module or the built output.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [ ] Every assertion in the file is classified as artefact or behaviour, and the
      behaviour ones are deleted (where `e2e/navigation.spec.ts`,
      `e2e/home-fidelity.spec.ts` or `e2e/narrow.spec.ts` already measures them) or
      rewritten against the module that exports the behaviour.
- [ ] No assertion reads `.svelte` or `.astro` source for a call, an attribute, a
      guard or a piece of state; built output (`dist/`) is still fair game.
- [ ] `bun test ./tests` and `bash scripts/ci.sh` are green.

**Notes (implementation):**

- The inventory's "14" is the count of `toContain` assertions; the file holds
  **26** `expect`/`expectIncludes` statements (**35** executions, two loops). After:
  **25** statements, **34** executions. Still **9** `it`-blocks: one is rewritten,
  none deleted. The ticket's "mostly on `Layout.astro`" was wrong — 12 of the 14
  read `src/styles/global.css` and only 2 read the layout.
- **Two descriptions of the subject changed, not just the assertions.** The first
  describe reads the site's *own* stylesheet, and there the file **is** the
  artefact: "the site must not write `box-sizing: border-box` / `--measure:` /
  `@layer …;`" can only be asked of the source, because the emitted bundle also
  carries the library's copy of every one of those. The second describe no longer
  reads the layout at all, so it is named `Global Page Shell (dist/)`.
- **Artefact, kept as-is** — 23 statements: the three site-owned rules (lead
  subtitle, `article > * + *`, heading rhythm), the three un-rebound `--measure*`
  tokens in the `theme` layer, the eight Base Styles the site may not duplicate,
  the two layer-order declarations, the two `.theme-*` utilities, the
  `base`-layer `main { inline-size }` absence, and the five landmark `hasElement`
  checks plus the two primitive classes — the last seven read `dist/index.html`.
- **Re-pointed at the artefact** — 2 statements: `import '../styles/global.css'`
  in `Layout.astro` is a shape, so the test now asks the *page*: it links a
  stylesheet, and `siteCss()` carries the site-owned lead rule
  (`header:is(h1,h2)+p`, compared whitespace-insensitively because the build
  minifies). That is also stronger: it fails if the build drops the sheet, which
  the import line could not notice. `expect(indexHtml).toMatch(/<nav[^>]*>/)`
  became `hasElement(indexHtml, 'nav', { 'aria-label': 'Primary' })` — same
  subject, but the label is the one `e2e/recipes.spec.ts` addresses.
- **Deleted, because another owner measures it:** the Home link's
  `aria-current="page"` (→ `tests/home-a11y.test.ts`, "renders the hero, the
  profile links in the footer, and no listings", and `e2e/home-fidelity.spec.ts`,
  "marks the current page with a filled pill and offers no switcher or chips");
  the layout's "zero `<style>` blocks" (→ the `style-block` guardrail,
  `scripts/lib/guardrails.ts` `checkStyleBlock`, unit-tested under
  `describe('style-block')` in `tests/guardrails.test.ts` and run over the live
  tree by `bun scripts/check-guardrails.ts` in the gate — no browser can see a
  source shape, and a test restating a guardrail is the second owner the standard
  warns about).
- **Kept, though close to a duplicate:** Notes and Projects are on the page but
  do *not* carry `aria-current`. Nothing else asserts the *absence* — the
  browser spec reads the first `[aria-current="page"]` link, which two current
  links would not trip — so the uniqueness stays here, on `dist/`.
- The local `siteCss` constant became `globalCss`, so importing the `siteCss()`
  helper does not shadow it.
- Verified by reading the emitted `dist/index.html` and `dist/_astro/*.css` for
  the three new expectations (`nav[aria-label="Primary"]`, one
  `rel="stylesheet"` link, `header:is(h1,h2)+p`) and by
  `bunx prettier --check tests/page-shell.test.ts`. Not run here, per the
  coordinator's no-build instruction: `bun test`, `bun run build`, the gate.
