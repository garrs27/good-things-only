# Good Things Only ☀️

A social feed that only shows good things happening in the world — kindness,
scientific breakthroughs, rescues and hope. Built for the
[poidh bounty #1627](https://poidh.xyz/base/bounty/1627)
("Build a social feed that only shows good things happening in the world").

## How it sources & refreshes content
- On every visit (and every 30 minutes) the page fetches the latest stories
  client-side from trusted positive-news RSS feeds: Good News Network,
  Positive News and Sunny Skyz (via the rss2json bridge).
- Stories are de-duplicated, sorted newest-first, and every card links back
  to the original publisher — no scraping, no rewritten headlines.
- If a feed is unreachable, a small cached seed of real, source-linked
  stories is shown instead, so the feed never goes blank.
- Category filters (Kindness / Planet / Breakthroughs / Animals), search,
  a deterministic "Good thing of the day", a shuffle button and per-story
  share links are all client-side. No account, no tracking, no backend.

## Run it
Open `index.html` in any browser, or serve the folder statically.
MIT-style: reuse freely, keep source links intact.
