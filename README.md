# Rimon: a gratitude pomegranate

A small web app for practicing gratitude (hakarat hatov) built around Jewish values.

- **Tap the pomegranate** and a seed pops out with a gratitude prompt.
- Prompts come from seven categories, each tied to a brachah or teaching:
  Asher Yatzar (your body), Ma'aseh Bereishit (creation), Hakarat HaTov (people),
  Shehakol (small things), Mitzvot, Gam Zu L'Tovah (hard days), Sameach B'Chelko (what you have).
- Typing is optional. Every "Thank You, Hashem" counts as a seed toward **613**, like the 613 mitzvot.
- Anything you write down is pinned to the **Board**, where you can search, filter by category,
  delete (with undo) and copy a thank-you message for the people you wrote about.
- Every Hebrew word comes with transliteration and an English translation, and the Board has a
  "Words in Rimon" glossary.
- Milestones at 18 (chai), 36, 100, 248, 365 and 613.

## Run it

It is one static page with no build step: open `index.html` in a browser, or host the folder
anywhere static (for example GitHub Pages). On a phone, use "Add to Home Screen".

Outside claude.ai, seeds are saved in the browser's localStorage on that device.
