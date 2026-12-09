# Copilot Instructions

## Project

A space exploration quiz ("Orbit Quiz") in a single `index.html`: 10 questions, progress bar, score counter, animated feedback, and an emoji results screen. HTML, CSS and JavaScript all live in that one file.

## Build, test, lint

There is no build step, package manager, test suite or linter. Open `index.html` directly in a browser (`start index.html` on Windows). To syntax-check the inline script, extract the `<script>` block and run it through `node --check` or `new Function(...)`.

## Architecture

- `questions` array holds the quiz content: `{ question, answers[4], correct (index), fact }`.
- Two screens toggled with the `hidden` attribute: `#quiz-screen` and `#result-screen`.
- State is three variables in the script's IIFE: `questionIndex`, `score`, `answered`.
- Flow: `renderQuestion()` → `selectAnswer()` → Next button → `showResults()`; `#restart` resets state.
- Results use `countUp()` to animate the score; the rank/emoji tiers are chosen in `showResults()`.

## Rules

- Keep everything in a single `index.html`. No server, frameworks, external fonts, CDN links or other dependencies.
- Colors come from the CSS custom properties in `:root`; light-mode values are overridden in the `prefers-color-scheme: light` block. Add new colors to both.
- Feedback colors: green (`--correct`) for correct, red (`--incorrect`) plus the `shake` animation for wrong.
- Keep it accessible: real `<button>` elements, visible `:focus-visible` outlines, move focus to the question title or Next button after each step, and use `aria-live` for score and feedback. Decorative emoji get `aria-hidden="true"`.
- Any animation must be covered by the `prefers-reduced-motion` rule; JS-driven animation (like `countUp`) must check `matchMedia` itself.
- Questions need exactly 4 answers and a valid `correct` index; keep the total at 10 (the progress `max` and labels are set from `questions.length`/the HTML).
- Insert answer text with `textContent` where possible; avoid `innerHTML` for new content.
