# 02 — `page-shell` Tests the Shell's Markup

**What to build:** `tests/page-shell.test.ts` holds **14** text assertions, mostly
on `Layout.astro` and the shell Region's markup. Apply ticket #01's standard: keep
what *is* the artefact (an inline script's bytes, a declaration the browser needs),
move what stands in for behaviour onto the module or the built output.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [x] Every assertion in the file is classified as artefact or behaviour, and the
      behaviour ones are deleted (where `e2e/navigation.spec.ts`,
      `e2e/home-fidelity.spec.ts` or `e2e/narrow.spec.ts` already measures them) or
      rewritten against the module that exports the behaviour.
- [x] No assertion reads `.svelte` or `.astro` source for a call, an attribute, a
      guard or a piece of state; built output (`dist/`) is still fair game.
- [x] `bun test ./tests` and `bash scripts/ci.sh` are green: 360 tests, gate
      green on 2026-12-11.

**Notes (implementation):**

- The inventory's "14" is a count of its own `toContain` sample, not the file:
  before, **26** `expect`/`expectIncludes` statements across **9** `it`-blocks
  (**35** executions, two loops); after, **25** / **34** / **9**. The ticket's
  "mostly on `Layout.astro`" had the file backwards — 2 statements read the
  layout, the rest read `src/styles/global.css`, and the landmark checks read
  `dist/index.html`.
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
  in `Layout.astro` is a shape, so the test now asks the *page*: it collects the
  `<link rel="stylesheet">` hrefs, reads those bytes under `dist/`, and requires
  the site-owned lead rule in them. Linking the sheet and carrying the rule are
  one assertion pair, so an unlinked or empty sheet fails; the match is
  whitespace-tolerant (the build minifies) but insists on the descendant
  combinator's own space, because `header:is(h1,h2)+p` is a different selector.
  `expect(indexHtml).toMatch(/<nav[^>]*>/)` became
  `hasElement(indexHtml, 'nav', { 'aria-label': 'Primary' })` — same subject, but
  the label is the one `e2e/recipes.spec.ts` addresses.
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
- Verified: `bun test ./tests` (360 pass) and `bash scripts/ci.sh` green on
  2026-12-11, after the review below.
- **Review fix:** the first draft stripped all whitespace before matching
  `header :is(h1, h2) + p`, which also strips the descendant combinator —
  `header:is(h1,h2)+p` would have passed. Now a whitespace-tolerant regex that
  requires the space, and the rule is looked for in the sheet the page links
  rather than in the concatenated `siteCss()`.
