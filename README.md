# rogers-right-wing

**Rogers Right Wing News** — a satirical New Zealand news front page. Single static
file: `index.html` (styles and content in one document, no build step).

## Weekly refresh

The front page is refreshed **once a week from current world affairs**.

Everything between the `<!-- CONTENT:START -->` and `<!-- CONTENT:END -->` markers in
`index.html` is the week's edition — ticker, date bar, articles, sidebar widgets and the
footer edition line. Everything above `CONTENT:START` (the `<style>` block) is the
template and should not change during a refresh.

### What gets updated each week

- Breaking-news ticker (6 items, duplicated so the scroll loops seamlessly)
- Date and weather in the top bar
- Hero article, plus NZ Politics / Rugby / World & Defence cards
- "Roger's Rant" opinion banner
- Sidebar: Fuel Watch price, Trending 5, sports table, Election 2026 tracker, Also in the News
- `Last refreshed:` comment at the top of the content block and the footer edition line

House style: real events, real numbers, dry satirical framing. The disclaimer in the
footer stays — Roger is not a real journalist.

The refresh is driven by a scheduled Claude session that researches the week's news and
commits the updated `index.html` directly to `main`.
