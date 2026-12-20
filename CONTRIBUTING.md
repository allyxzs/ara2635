# Contributing to ARA 2635 — Mountaineer · Snow

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that keep the page fast, offline-friendly and honest about mountain safety are especially welcome.

## Ground rules
- **Local-first, always.** The agent is a single `index.html` with no build step, no account, no tracking and no network calls. Do not add analytics, CDNs, web fonts or remote APIs; if a feature needs data, embed it or let the user type it.
- **Trilingual parity (i18n).** Every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and the same placeholders. When you add or change a label, hint, result sentence or guide paragraph, update all three languages in the same commit. A string present in only one language is a bug.
- **Safety honesty.** Wind-chill and snow-water results are planning aids. Never present them as a forecast, avalanche advice or a go/no-go decision, and keep the safety notes visible in all three languages.
- **Small, specific commits.** One concern per commit, with a message that says what changed (for example, `Clarify wet-snow density hint in PT and ES`).

## Running the tests
You need Node 20 (the same version CI uses). From the repository root:

```sh
node tests/run.mjs
```

The suite checks that `index.html` keeps its trilingual strings, the snow tools (`data-tool` hooks), the banner reference and the expected structure. It must pass before and after your change. If you intentionally change a checked string, update the test in the same commit and explain why in the message.

## Making a change
1. Open `index.html` in a browser and reproduce or preview the behaviour; test with the network disabled to prove the local-first promise still holds.
2. Switch through EN, PT and ES and confirm no label overflows, truncates or falls back to another language.
3. Try edge inputs: calm wind (0 km/h), very cold air, zero snow depth and wet-snow densities. Results should stay finite and plainly worded.
4. Update `docs/guide.md` and `examples/scenarios.md` when behaviour or wording changes, keeping the three languages in parity.
5. Run `node tests/run.mjs`, then open a pull request describing what changed, in which languages, and how you verified it.

## Style
- Plain, warm, precise language; short sentences in result text.
- Metric units first (°C, km/h, cm, mm), matching the existing tools.
- No new dependencies. Vanilla HTML, CSS and JavaScript only.
- Keep the Snow theme and Mountaineer voice: concrete mountain situations over generic climate prose.

## Reporting issues
Include the language selected, the exact inputs, the result shown, the result you expected, and your browser. For translation issues, quote the current string and propose the corrected one.
