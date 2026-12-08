# Rimon: a gratitude pomegranate

A small web app for practicing gratitude (hakarat hatov) built around Jewish values.

- **Tap the 3D pomegranate** (or drag to turn it) and a glass seed pops out with a gratitude prompt
  on a frosted-glass card. Collected seeds pile up around the pomegranate.
- Prompts come from seven categories, each tied to a brachah or teaching:
  Asher Yatzar (your body), Ma'aseh Bereishit (creation), Hakarat HaTov (people),
  Shehakol (small things), Mitzvot, Gam Zu L'Tovah (hard days), Sameach B'Chelko (what you have).
- Typing is optional. Every "Thank You, Hashem" counts as a seed toward **613**, like the 613 mitzvot.
- Anything you write down is pinned to the **Board**, where you can search, filter by category,
  delete (with undo) and copy a thank-you message for the people you wrote about.
- Every Hebrew word comes with transliteration and an English translation, and the Board has a
  "Words" tab with a glossary.
- A row of the last seven days shows which days you collected seeds.
- Milestones at 18 (chai), 36, 100, 248, 365 and 613.

## Run it

It is one static page with no build step (Three.js loads from cdnjs; without WebGL a flat
pomegranate is shown instead): open `index.html` in a browser, or host the folder
anywhere static (for example GitHub Pages). On a phone, use "Add to Home Screen".

Outside claude.ai, seeds are saved in the browser's localStorage on that device.
