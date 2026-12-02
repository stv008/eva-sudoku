# Product

<!-- impeccable:product-schema 1 -->

> Written by `/impeccable init` on 2026-12-02 without a live interview. Facts come from `README.md` and `index.html` (cited). Lines marked *(inferred)* are readings of that evidence, not confirmed answers; open items are marked **[unverified — ask Marius]**.

## Platform

web

## Users

- Primary: Eva, the child the game was made for ("A pastel Sudoku game made for Eva", `README.md`). **[unverified — ask Marius]** age range and reading level, which decide how much text and which sizes future work can assume.
- Secondary: family members who share a device or the Claude artifact and compete on the family ladder (`README.md`, "Family ladder").
- Situation *(inferred)*: short solo play sessions on a phone or tablet, sometimes on a computer; the README lists phones, tablets and computers.

## Product Purpose

A bilingual (Romanian and English) Sudoku that grows with the player: from a 4×4 grid that uses coloured shapes instead of numbers, through 6×6, to classic 9×9, each at three difficulty levels (`README.md`). Success *(inferred)*: Eva keeps playing and moving up the sizes, and the family ladder gives a reason to replay.

## Positioning

*(inferred)* A personal, family-scale game rather than a generic Sudoku app: named for one child, with a Romanian-first progression (*Primii pași*, *Exploratoare*, *Campioană*), and a ladder that rewards clean solves over fast, messy ones (each hint adds 15 s, each mistake 10 s). **[unverified — ask Marius]**

## Operating Context

- Played in the browser at https://stv008.github.io/eva-sudoku/ and installable to the home screen (`manifest.webmanifest`, `icons/`, `apple-touch-icon.png`).
- Each player picks their name before playing (`README.md`).
- The same page also runs as a Claude artifact, where it keeps one shared ladder for signed-in family members (`README.md`; `index.html` uses `window.claude.use("db")` and `window.claude.use("user")` when present).

## Capabilities and Constraints

- Sizes: *Primii pași* 4×4 (shapes), *Exploratoare* 6×6, *Campioană* 9×9; levels easy / medium / hard worth 1, 2 or 3 stars.
- Helpers switchable on the start screen: hint button, red highlighting for wrong squares.
- Every puzzle is generated in the browser and has exactly one solution.
- Keyboard play: digits, arrows, Backspace, H for a hint.
- Light and dark mode.
- **Storage and privacy:** on the website, players, stars and best times live only in `localStorage` on each device; no accounts, no server, no tracking (`README.md`). Future work must keep it that way unless Marius decides otherwise.
- **Single-file build:** `index.html` holds markup, styles and script, with no build step and no dependencies apart from two Google Fonts with system fallbacks (`README.md`).
- Published by GitHub Pages from the root of `main` (`README.md`); merging to `main` publishes.

## Brand Commitments

- Name: "Eva's Sudoku · Sudoku-ul Evei" (`README.md`); app name "Eva's Sudoku", short name "Sudoku" (`manifest.webmanifest`).
- Bilingual RO/EN with an in-game language switch; the page opens in Romanian (`index.html`: `lang="ro"`, `lang-ro` / `lang-en` buttons).
- Sister app: Eva's Gomoku (`stv008/eva-gomoku`) states it is the sister app of this game; changes to shared conventions should be considered for both.
- Cat app icon for home screen and browser tab (commit `ba795aa`).

## Evidence on Hand

- Game copy in Romanian and English inside `index.html`.
- App icons in `icons/` and `apple-touch-icon.png`.
- No testimonials, ratings or usage data exist; do not invent any.

## Product Principles

*(inferred from the README; confirm with Marius)*
1. A child can play alone: helpers are optional and switchable, never forced.
2. Correct play is rewarded over fast play.
3. Family data stays on the family's own devices.
4. Zero build, zero dependencies: one file that anyone can open.

## Accessibility & Inclusion

Observed in `index.html`, not a confirmed standard: full keyboard play, ARIA labels and states (`aria-pressed`, `aria-live`, `aria-modal`), `prefers-reduced-motion` and `prefers-color-scheme` handling. **[unverified — ask Marius]** whether to commit to a target such as WCAG 2.2 AA.
