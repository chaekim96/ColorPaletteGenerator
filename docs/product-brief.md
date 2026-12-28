# Color Palette Generator: PRD

My PRD for Color Palette Generator, from the [blueprint template](https://github.com/chaekim96/product-blueprint/blob/main/prd-template.md). It shipped before this file existed, so it was filled in afterward from the code, the git history, the README, [CLAUDE.md](../CLAUDE.md) and the [case page](https://chaekim.vercel.app/projects/palette-generator) on 2026-12-28.

Anything marked **TBD** needs my input. Nothing here is guessed: if the repo doesn't show it, it says so.

| Field | Value |
| --- | --- |
| Product | Color Palette Generator |
| One-line pitch | Brand colors and fonts for founders who aren't designers. |
| Owner | Chae Kim |
| Builder | Figma Make (first export), then Claude Code |
| Theme | Its own: gray-50 background, full-height swatch columns, a floating white blurred toolbar, shadcn/ui buttons. Not Signal or Paper (see [design system](https://github.com/chaekim96/product-blueprint/blob/main/design-system.md)) |
| Mark accent | None: a multicolor build on a dark tile `#1c1c1b` (see [marks rule 6](https://github.com/chaekim96/product-blueprint/blob/main/brand/marks.md#rules)) |
| Portfolio page | `/projects/palette-generator` |
| Loop | 1 |
| Started | 2026-09-30 (first commit) |

---

## 1. Discover

**Problem in one sentence:** Founders need a brand look long before they can hire a designer, and most palette tools stop at five pretty colors without saying which is the button, which is the text, or whether anyone can read it (case page).

**Who has it (be specific):** Startup founders and generalists with no design background who need a usable palette and font pairing fast (CLAUDE.md).

**Evidence it's real:**

1. TBD
2. TBD
3. TBD

**What they do today instead:** other palette generators, which hand over five colors with no roles and no contrast check (case page). TBD: name them.

### Gate G1: Problem

| Check | Pass? |
| --- | --- |
| Problem fits in one sentence without "and" | No. The case page's version has two parts. A tighter one: "Palette tools give non-designers colors without telling them which color does which job." |
| A named type of user, not "everyone" | Yes (founders and generalists with no design background) |
| At least 3 pieces of evidence | No |
| You know the current workaround | Partly (other palette tools, unnamed) |

---

## 2. Define

**Hypothesis:** TBD. A draft to confirm: if a non-designer gets colors with a job each, a font pairing and a contrast check, they'll reach a palette they ship, measured by palettes exported or shared.

**Primary metric (one only):** TBD. Candidate: share of sessions that end in an export or a copied share link. CLAUDE.md lists Vercel Web Analytics as planned; it isn't installed yet, so nothing is measured.

**Target and timeframe:** TBD

**Core flow:**

1. Describe the project in a sentence, or pick a mood or a brand color.
2. Lock the colors you like and regenerate the rest.
3. See the palette on a sample website, with a font pairing.
4. Fix any failing contrast with one click.
5. Export the code or share the link.

**In scope (v1):** all shipped:

- Seven moods, or a brand color to start from, generated in OKLCH
- A one-sentence description that suggests a palette (keyword matching, no AI)
- Lock and regenerate, by keyboard and touch
- 25 curated Google Fonts pairings matched to the mood
- Five color roles (background, text, primary, accent, supporting) painted on a sample homepage
- WCAG AA and AAA badges with the smallest fix suggested
- Export to CSS variables, Tailwind v4 and v3, a Google Fonts embed, or a PNG
- The whole palette in the URL; old `?colors=` links still open
- Explore: moods and brand colors from a weekly scan of 121 startup homepages

**Not doing (v1):**

- Accounts or saved palettes (a palette lives only in its link)
- A backend or database
- Scanning design galleries like Dribbble, Behance or Awwwards (their terms forbid scraping)
- AI-generated palettes (the generator and the description parser are rules in code)

**Risks and open questions:**

- **The generator is hard to use on a phone.** At 375px wide, the floating toolbar covers most of the palette, hex codes are cut off ("#1b4" instead of "#1b4332"), the describe box is clipped, and the page scrolls sideways (547px wide). Home and Explore fit. CLAUDE.md says everything must work on touch.
- **No analytics,** so there's no way to tell whether anyone exports or shares.
- **Explore depends on a weekly scan.** Sites that block the scan are skipped: 101 of 121 were read on 2026-12-21. It's only as current as the last run.
- **The interface has no automated tests.** The 78 tests cover the logic only.

### Gate G2: Brief

| Check | Pass? |
| --- | --- |
| Hypothesis is written and dated | No (draft above, not confirmed) |
| One primary metric with a target | No |
| Core flow is 5 steps or fewer | Yes |
| "Not doing" list has at least 3 items | Yes |

---

## 3. Design

**Theme:** full-height swatch columns on gray-50, a floating white/90 blurred toolbar, shadcn/ui buttons, sonner toasts (CLAUDE.md conventions). Each swatch is labeled with its job.

**Accent color (token):** none. The user's palette is the color; the interface stays neutral (black buttons, white panels).

**Font:** the interface uses a system sans. The palette's own pairing is drawn from 25 Google Fonts pairs.

**Key screens:**

| Screen | Purpose | Primary action |
| --- | --- | --- |
| Home (`/`) | Choose to generate or explore | Generate |
| Generator: Palette (`/generate`) | Build and tune the palette | Generate (Space) |
| Generator: Website preview | See the palette on a sample homepage, check contrast | Fix a failing pair |
| Export dialog | Take the palette into code | Copy |
| Explore (`/explore`) | See which moods and colors are common now | Open a palette |

**Headline and subhead:** "Brand colors and fonts for founders who aren't designers." (page description)

### Build mark

| Field | Value |
| --- | --- |
| Pictogram (what the build does, no letters) | A fan of five paint-swatch strips |
| Spark (the one detail that turns white) | The off-white pivot pin |
| Accent and nearest neighbor | Dark tile `#1c1c1b`; the strips borrow other builds' accents (multicolor rule) |
| `npm run check:mark` result | PASS (2026-12-28) |
| Checked at 16px next to its neighbors | Yes (portfolio home grid) |
| Avoids other companies' logos and colors | Yes |

### Gate G3: Design

Not scored yet. Score with the [design rubric](https://github.com/chaekim96/product-blueprint/blob/main/design-system.md#design-rubric-gate-g3). The phone layout above would cost points.

| D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

| Brand check | Pass? |
| --- | --- |
| The product uses its own theme, not my Stamp look | Yes |
| The brush name mark doesn't appear anywhere in the product | Yes |
| The mark passes `npm run check:mark` | Yes |

---

## 4. Build

**Repo:** [chaekim96/ColorPaletteGenerator](https://github.com/chaekim96/ColorPaletteGenerator)

**Preview URL:** https://color-palette-generator-three-sand.vercel.app

**Stack notes:**

- Vite 6, React 18, TypeScript (strict), Tailwind v4, shadcn/ui (Radix), `culori` for OKLCH color math, on Vercel.
- No backend and no database. State lives in the URL; Explore reads a static JSON file.
- A GitHub Action runs a Playwright scan every week and commits the new `src/data/trending.json`.
- The palette generator is tuned against a 97-palette benchmark of curated UI color combinations from Figma's resource library, checked in `palette.test.ts`.

**AI features:** none. Palettes, roles, contrast fixes and the description parser are all rules in code.

| Feature | Prompt ID | Model | Called from |
| --- | --- | --- | --- |
| none | | | |

### Gate G4: Build

Checked 2026-12-28 on a local production build (`npm run build` and `vite preview`).

| Check | Pass? |
| --- | --- |
| Core flow works end to end | Yes: generate, reload and legacy `?colors=` links all keep the palette |
| Works at 375px and 1440px | **No** on the generator at 375px (sideways scroll, hidden swatches, cut-off hex codes). Home and Explore pass. 1440px passes. |
| No console errors on the core flow | Yes, none on Home, Generate or Explore |
| No API keys or secrets in client code | Yes; there are none |
| Empty, loading and error states exist | Not checked |
| Data survives a page reload | Yes: the palette lives in the URL |

`npm test`: 78 of 78 pass. `npm ci` and `npm run build` pass.

---

## 5. Evaluate

**AI feature evals:** not applicable (no AI features).

**Quality check (this build's equivalent):** the generator's output is tested against the 97-palette benchmark, and the contrast logic against WCAG 2.x relative luminance, in the 78 Vitest tests.

**Usability check:** not run. TBD: has a founder used it? Where did they get stuck?

| Person | Finished unaided? | Where they got stuck |
| --- | --- | --- |
| | | |

### Gate G5: Quality

| Check | Pass? |
| --- | --- |
| Every AI feature meets its pass target | Not applicable |
| Prompt-injection and empty-input cases pass | Not applicable. TBD: an empty description box. |
| At least 3 of 5 users finish the core task unaided | Not run |
| Top usability issue is fixed or logged | Logged: the phone layout (see Risks) |

---

## 6. Ship

**Live URL:** https://color-palette-generator-three-sand.vercel.app

**Name and domain check:** the title, description, `og:url` and share image all say Color Palette Generator and match the live URL (renamed everywhere 2026-12-19). There's no canonical link.

**Baseline (day 1) for primary metric:** not recorded (no analytics).

### Gate G6: Launch

| Check | Pass? |
| --- | --- |
| Name, title, meta and canonical URL match | Partly: no canonical link |
| OG image and description set | Yes |
| Analytics tracks the primary metric | No (Vercel Web Analytics is planned, not installed) |
| AI calls run on the server | Not applicable |
| Baseline recorded | No |
| Launch post written and scheduled | TBD |
| Launch post and README pass `eval-copy-review` | README: yes (updated 2026-12-18) |

---

## 7. Show it (portfolio)

| Item | Done? | Link or note |
| --- | --- | --- |
| Case page `scripts/projects/palette-generator.py` | Yes | [/projects/palette-generator](https://chaekim.vercel.app/projects/palette-generator) |
| Mark `assets/img/brand/palette-generator-2.svg`, listed in marks.md | Yes | Dark tile, multicolor |
| Share card and touch icon rendered | Yes | Share card re-rendered with the new name 2026-12-19 |
| Profile README row | Yes | |
| Sample data labeled in every screenshot | Yes | README: Northwind is a sample homepage with placeholder copy; Explore is dated October 6, 2026 |
| Status is honest | Yes | README Status: no accounts, logic tested, interface tested by hand |

---

## Decision log

From commits, CLAUDE.md and the case page. The options weighed at the time weren't written down, so that column says so.

| Date | Decision | Options considered | Why this one |
| --- | --- | --- | --- |
| 2026-09-30 | Start from a Figma Make export, then rebuild feature by feature | Not recorded | TBD |
| 2026-09-30 | One rule for every feature: does it get a non-designer to a shippable palette faster? | Not recorded | Keeps the scope on the user who isn't a designer |
| 2026-09-30 | Color math in OKLCH, contrast in WCAG 2.x luminance | YIQ brightness (rejected in CLAUDE.md) | Even steps across hues; contrast that matches the standard |
| 2026-09-30 | Never change a brand color; use readable text shades instead | Adjust the brand color to pass contrast | A founder's brand color has to stay exact |
| 2026-10-01 | Keep all state in the URL | Accounts and a database | Sharing is copying a link, and there's nothing to run |
| 2026-10-05 | Tune moods against a 97-palette benchmark | Tune by eye | Set a measurable target (done after v1; the case page says it should have come first) |
| 2026-10-05 | Explore scans curated public homepages only, respecting robots.txt | Design galleries | Their terms forbid scraping |

## Results and next loop

**Hypothesis held?** Unclear. No hypothesis or metric was set.

**What we learned:** build the benchmark before the generator. Tuning against real palettes only started after the first version worked (case page).

**Lesson for the blueprint:** TBD. The benchmark-first habit isn't in [lessons.md](https://github.com/chaekim96/product-blueprint/blob/main/lessons.md) yet. Add it if it should apply to every build that generates something.

**Next problem to take into Discover:** TBD. The phone layout is the first fix.

## Changelog

| Date | Loop | Change |
| --- | --- | --- |
| 2026-12-28 | 1 | PRD written after the fact from the code, history, README, CLAUDE.md and case page. Tests and build run locally; G4 checked at 375px and 1440px. |
