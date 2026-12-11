# 07 — `paper-texture` Tests the Tokens

**What to build:** `tests/paper-texture.test.ts` holds **3** text assertions on the
texture tokens. Smallest of the set: confirm each asserts on a token or an emitted
rule, and leave it alone if it does.

**Blocked by:** #01
**Status:** `done` — 2026-12-11.

**Acceptance Criteria:**

- [x] Each of the 3 assertions asserts on a token declaration or on built CSS, not
      on a component's source.
- [x] `bun test ./tests` and `bash scripts/ci.sh` are green: 360 tests, gate
      green on 2026-12-11.

**Notes (implementation):**

- **Nothing changed in the test**, and that is the ticket's answer: the three
  assertions already read the declarations that *are* the texture tokens, not a
  component's source. No edit to `tests/paper-texture.test.ts`.
- All three read `src/styles/global.css` through the file's own `rules()` reader —
  the declaring stylesheet, which the standard names as fair game (*"a
  declaration, a token, a stylesheet rule"*), not `HeroSearch.svelte`-style
  component source. They are the tile's light root, dark root and switched-off
  cases, all three in `describe('global.css — a tile on the root per scheme, …')`.
  The `grain.svg` sweep the file also contains is in
  `describe('the tile is the only grain on the page')` and is not one of the
  three: it asserts an absence across `src/`, which no single artefact can own. 
- **Light root:** `background-image` contains `paper-light.png`,
  `background-repeat` is `repeat`, `background-blend-mode` is `multiply` — the
  four declarations of the `:root` rule in `@layer base`
  (`global.css:131-137`). **Unchanged.**
- **Dark root:** `background-image` contains `paper-dark.png` and
  `background-blend-mode` is `overlay` — the same `:root` rule under
  `@media (prefers-color-scheme: dark)` (`global.css:144-149`). **Unchanged.**
- **Switched off:** the `background-image: none` declaration on `:root`
  (`global.css:151-154`) plus the preludes it sits under — `print`,
  `(prefers-reduced-data: reduce)`, `(forced-colors: active)`. **Unchanged.**
- Those declarations are also what ships: `dist/_astro/Layout.*.css` carries
  `background-image:url(/_astro/paper-light.CGCmh_xH.png)` under `multiply`,
  `url(/_astro/paper-dark.P45fyisE.png)` under `overlay` in the dark media query,
  and `@media print,(prefers-reduced-data:reduce),(forced-colors:active){:root{background-image:none}}`.
  So the source rule and the emitted rule say the same thing; the source is the
  token's home, not one arrangement of a behaviour.
- **Why not re-pointed at `siteCss()` anyway:** the emitted CSS differs in two
  ways the assertions would have to absorb — the tile URL is content-hashed
  (`paper-light.CGCmh_xH.png`, so `toContain('paper-light.png')` stops matching)
  and the preludes are minified (`(prefers-color-scheme:dark)`, no space), while
  `ruleFor()` matches the authored spelling exactly. That is a normalisation layer
  over `siteCss()` buying no extra claim, and it would add `beforeAll(ensureBuilt)`
  to a file that needs no build today. Left alone deliberately, not by oversight.
- The neighbouring assertion that `:root body`'s `background-color` is
  `transparent` (`global.css:139-141`) is the same shape — a declaration — and is
  likewise unchanged.
- Out of scope, recorded here rather than changed: the file still reads
  `src/regions/shell/SiteHeader.astro` for the header scrim's `color-mix` and
  sweeps `src/` for `feTurbulence`/`mix-blend-mode`/`grain.svg`. The first is the
  only remaining component-source read in this file and would be the candidate for
  a later re-point (the built stylesheet does carry
  `color-mix(in srgb, var(--surface-canvas) 30%, transparent)`); the sweeps assert
  the *absence* of a mechanism across the tree, which no single artefact can
  express.
- Gate: `bun test ./tests` (360 pass) and `bash scripts/ci.sh` green on
  2026-12-11 — the no-op run the ticket's AC asks for.
