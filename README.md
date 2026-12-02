# CirclePay

Pay the people who reply to you on X. Give an agent an `@handle`, a circle size and a pool. It ranks the top engagers, splits the pool by rank, checks each recipient's wallet through PayBox only (never scraped from posts), and returns a shareable card. It never sends money without your confirmation.

**Works with Grok, Claude, ChatGPT and Grok Bot.** Open [CirclePay](https://circlepay.site) to launch one with the prompt filled in.

## Run it in any agent

Paste this, with your own values:

```
Run CirclePay for @yourhandle, 5 people, $100 pool (weighted split).
Follow https://raw.githubusercontent.com/erthxn/CirclePay/main/SPEC.md exactly.
```

| Input | |
|---|---|
| `@handle` | Required |
| `people` | `1–10`, default `5` |
| `pool_usd` | Optional, `$1–$10,000`, split by rank to the cent |

## What you get

1. Top engagers from the last 7 days, ranked.
2. A weighted split that sums exactly to your pool.
3. A PayBox check on every wallet; unconnected ones are flagged, never paid.
4. A 1080×1080 card built as SVG and delivered as an inline PNG **first** (always, even if PayBox is not connected), with Download as the primary action (never a `.svg` file), identical across agents. Keep text to a compact table and one short line.

Everything is defined in [SPEC.md](SPEC.md). The card layout is a per-number lookup in [`formats/`](formats):

```
formats/
├── BASE.md          shared: canvas, fonts, background, decoration, footer, rules
├── scale-1.md … scale-10.md   one file per `people` value (preview image on line 1, then exact coordinates)
└── previews/        scale-1.png … scale-10.png
```

Agents read `formats/BASE.md` plus **only** `formats/scale-<people>.md`, never the other nine. Everything is self-contained in this repo, with no external fetches.

---

Built by [Majek Ay](https://x.com/erthxn).
