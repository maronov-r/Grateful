# Kosi: my cup overflows

A small web app for practicing gratitude (hakarat hatov) built around Jewish values. The name comes
from Tehillim (Psalms) 23:5, *kosi r'vayah*, "my cup overflows."

- **Press and hold the cup.** A 3D glass kiddush cup on a silver stem fills with golden light and
  trembles as it gets full. Let go early and it drains back.
- **Hold until it overflows** and it bursts into golden sparks, revealing a gratitude prompt on a
  frosted-glass card.
- Prompts come from seven categories, each tied to a brachah or teaching:
  Asher Yatzar (your body), Ma'aseh Bereishit (creation), Hakarat HaTov (people),
  Shehakol (small things), Mitzvot, Gam Zu L'Tovah (hard days), Sameach B'Chelko (what you have).
- Every Hebrew word comes with transliteration and an English translation, and the **Words** tab is a glossary.
- Typing is optional. Anything you write goes to the **Board**, where you can search, filter by category,
  delete (with undo) and copy a thank-you message for the people you wrote about.
- Today's count, an all-time total, a streak and a row of the last seven days show your rhythm.
- Milestones at 18 (chai), 36, 100 (Rabbi Meir's 100 brachot a day), 180, 365, 500 and 1,000.

## Run it

One static page with no build step (Three.js loads from cdnjs; without WebGL a flat cup is shown).
Open `index.html` in a browser, or host the folder anywhere static, such as GitHub Pages. On a phone,
use "Add to Home Screen".

Outside claude.ai, entries are saved in the browser's localStorage on that device.
