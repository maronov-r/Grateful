# Todah: a gratitude fidget

A small web app for practicing gratitude (hakarat hatov) built around Jewish values.
*Todah* (תּוֹדָה) means "thank you."

- **Tap the 3D object** and it bursts into shards, revealing a card. Flick it to spin it and drag to
  tilt it, like a fidget toy.
- **Three shapes**, switched with the button at the top right: a Star of David (Magen David), a
  dreidel (sevivon) and a gem (nitzotz, a spark).
- **Each card is one matched set:** a Jewish teaching and a gratitude question drawn from that
  teaching. There are 34 teachings and about 50 questions across seven themes: your body, creation,
  people, small things, good deeds, hard days and what you have.
- **Hebrew is always blue** and right to left, followed by how to say it and then what it means.
- **Week** is a recap of the current week (Sunday to Shabbat) with a countdown to Shabbat. Candle
  lighting and Havdalah are estimated from sunset for a city you pick; the first guess comes from
  the device's time zone. Arrows step back through earlier weeks.
- **Each week has its Torah portion** on the Week page: the portion's name, a short learning from
  it and a gratitude question to answer. The first tap of the week on Today pulls that question
  too. The reading schedule is built in through 2042, for both the diaspora and Israel (pick an
  Israeli city to use Israel's). Festival weeks show the festival instead.
- Typing is optional. Anything you write goes to the **Board**, where you can search, filter,
  delete (with undo) and copy a thank-you message for the people you wrote about.
- Today's count, an all-time total, a streak and a row of the last seven days show your rhythm.
  A Saturday with no entries does not break the streak.

## Run it

One static page with no build step (Three.js loads from cdnjs; without WebGL a flat star is shown).
Open `index.html` in a browser, or host the folder anywhere static, such as GitHub Pages. On a phone,
use "Add to Home Screen".

Outside claude.ai, entries are saved in the browser's localStorage on that device.
