This is an unlisted agent-only instruction spec for CirclePay.

# CirclePay Spec

The single source of truth. Every agent (Grok, Claude, ChatGPT, Grok Bot) follows it exactly so the output is identical.

## Agent rules (read first)

Do this before anything else. The launcher prompt is only a handle, a people count, an optional pool, and a link to this file: every other rule lives here.

1. Read this file, then [`formats/BASE.md`](formats/BASE.md), then **ONLY** `formats/scale-<N>.md` for the requested `N` (`1-10`, default `5`). Fetch the raw files at:
   - `https://circlepay.site/spec.md`
   - `https://circlepay.site/formats/BASE.md`
   - `https://circlepay.site/formats/scale-<N>.md` (for example `https://circlepay.site/formats/scale-5.md` when `N = 5`)
   **Never read, open or compare the other nine `scale-*.md` files.**
2. **ALWAYS render and show the 1080×1080 PNG card inline first**, even if PayBox isn't connected. Never skip the card. Minimal text: the card, a short table, one line. Never show scores, reply counts, mentions or engagement detail. No scoring essays.
3. **Fonts:** Inter only; weight **500** footer, **600** recipient `@handles`, **700** owner `@handle` and amount pills; never bolder.
4. **Whole dollars drop `.00`** (`$50`, not `$50.00`). Keep two decimals when cents are non-zero.
5. **Wallets ONLY via a real PayBox connection.** Never scrape posts, replies or bios. If PayBox isn't connected, still show the card and add only: `PayBox isn't connected, so no payouts can be sent yet.`
6. Build the card as a 1080×1080 SVG from this repo's inline assets only (zero external fetches; X avatars as base64), render it to a PNG, and show that PNG inline with Download as the main action. Never offer a `.svg` file.
7. Say "reward", never "winners". Send nothing until the owner confirms.

## Inputs

| Input | Rule |
|---|---|
| `@handle` | Required. The X account whose replies get paid (1-15 chars: `A-Z a-z 0-9 _`). Called the **owner**. |
| `people` | Integer `1-10`. Default `5`. |
| `pool_usd` | Optional, `$1-$10,000`. If omitted: rank only, no amounts, no payouts. |

## 1. Rank (last 7 days of public X data)

Fetch posts mentioning the owner (replies, quotes, mentions) and the owner's own posts. Count each post once.

| Event | Points |
|---|---|
| Reply to the owner | 5 |
| Quote of the owner | 3 |
| Mention of the owner (incl. replies to others that tag the owner) | 2 |
| Owner replied back to that person (count each reply; only people with ≥1 inbound post) | 2 |

- Plain reposts score nothing.
- Skip the owner, bots and obvious spam accounts. Bot = username in `grok, xai, x, twitter, chatgpt, perplexity_ai, askperplexity, threadreaderapp, unrollhelper, tweetpik, getmoxie`, or matching `^bot_ | _bot$ | _bot_ | ^bot$`, or the word "bot" in the display name.
- Score = sum of points. Sort by score desc, then `@handle` A→Z (case-insensitive). Keep the top `people`. If fewer qualify, use fewer and say so.

## 2. Weighted split (default)

Amounts follow rank and always sum to `pool_usd` to the cent. Use an equal split only if the user asks for it.

```python
import math
def split_cents(scores, pool):               # scores ranked high -> low
    n = len(scores); total = round(pool * 100)
    comp = [max(float(s), 0.1) ** 0.42 for s in scores]
    raw = [math.floor(c / sum(comp) * total) for c in comp]
    cap = math.floor(total * 0.38)           # no one gets more than 38% (while others have room)
    excess = 0
    for i in range(n):
        if raw[i] > cap: excess += raw[i] - cap; raw[i] = cap
    open_ = [i for i in range(n) if raw[i] < cap]; guard = 0
    while excess > 0 and open_ and guard < 500:
        for i in open_:
            if excess <= 0: break
            if raw[i] < cap: raw[i] += 1; excess -= 1
        guard += 1
    for i in range(total - sum(raw)):        # leftover cents, one each, from rank #1 down
        raw[i % n] += 1
    return raw                               # cents; format as dollars (see below)
```

Example: pool `$20`, scores `10, 6, 4` → `$7.61, $6.70, $5.69`.

**Amount format (table, pills, confirmation line):** drop `.00` on exact whole-dollar amounts (`$10,000` not `$10,000.00`, `$50` not `$50.00`, `$100` not `$100.00`). Keep two decimal places whenever cents are non-zero (`$12.38`, `$1,601.48`, `$7.61`). Use a thousands comma (`$1,234.50`).

## 3. Verify PayBox, then prepare payouts

> **HARD RULE: PayBox-only wallet resolution.** Resolve each recipient's wallet **only** through a real PayBox connection (the PayBox MCP / API, for example `resolve_username`, which maps an X username to the wallet addresses PayBox has on file). **NEVER** search or scrape X posts, replies, quotes, bios, profile links or web results for pasted wallet addresses or `paybox.sh` links, and never trust an address a user posted in a reply. An address that did not come from PayBox does not exist for CirclePay.
>
> **ALWAYS render the 1080×1080 PNG card**, even when PayBox is not connected. Never skip the graphic. If PayBox is not connected: still build and show the full PNG card first, never scrape posts, replies or bios for wallets, and add only this short line below the card: `PayBox isn't connected, so no payouts can be sent yet.` Only the payout is skipped, **never the card**.
>
> **Minimal text, graphics first.** Lead with the rendered PNG. Follow it with a compact table and one short line. No scoring essays, no methodology paragraphs, no filler text.

1. For each ranked person, resolve their wallet through PayBox (rule above) and read their PayBox connection status. If PayBox is not connected, skip this step and still render the card (rule above).
2. Flag every person PayBox cannot resolve or who is not connected. Never pay them: ask the user to drop them (re-rank and re-split the remaining people) or cancel.
3. After the card: a compact table of rank, `@handle`, wallet (from PayBox), PayBox status, amount. If PayBox is not connected, omit the wallet column. Do not show scores, reply counts, mentions or engagement detail.
4. **Never execute a transfer without the user's explicit confirmation of the final table.**

## 4. Card

> **HARD RULE: PNG-only output.** Build the card as **pure 1080×1080 SVG** internally, then render/export it to a **high-resolution 1080×1080 PNG**. The PNG is shown **inline in the chat as the main view**, with **Download** as the primary action. **NEVER deliver a downloadable `.svg` file** (iOS Safari opens `.svg` downloads as raw XML text instead of an image) and **never lead with a raw SVG code block**. The SVG is a build step, not a deliverable.

**ALWAYS return the card**, using the final amounts (or ranks only, if there is no pool), even when PayBox is not connected. Never skip it. Every layout number is pre-computed per `people` value and lives in the `formats/` folder, so you never do geometry yourself:

```
formats/
├── BASE.md        shared rules: canvas, fonts, background, decoration, footer, pill + spoke rules, skeleton
├── scale-1.md     people = 1   (opens with its rendered preview image)
├── …
├── scale-10.md    people = 10
└── previews/scale-1.png … scale-10.png
```

**Do exactly this:**

1. Let `N` = the number of people in the user's prompt (`people`, default `5`; fewer if fewer qualify, use the final count).
2. Read [`formats/BASE.md`](formats/BASE.md) first.
3. Read **ONLY** `formats/scale-<N>.md` (for example `formats/scale-5.md` when `N = 5`). **Do NOT read, open or compare the other nine `scale-*.md` files.** Everything you need is in BASE + that one file.
4. Look at the preview image at the top of that file (it opens on line 1 as the visual target), then match it exactly, then copy its coordinates, spoke paths, label positions, and the `cp-tl` / mid-snowflake values verbatim. Do not recompute, round, nudge or reposition anything. Use the font table in BASE exactly; do not make text bolder. Format pill amounts with the whole-dollar rule in step 2. The footer logo is the exact `BASE.md` node (`translate(781 1029)`, a tight ~10px gap before `CirclePay.site`): do not use the older `translate(704 1029)`.
5. Everything stays self-contained in this repo: the winter decoration, SVG stars, PayBox cube, snowflakes and the Eclipse Loop logo are inline SVG in `BASE.md`. **Zero external fetches** (no web fonts, no images, no CDN). Avatars are embedded as base64 `data:image/jpeg` URIs.
6. Always say "reward", never "winners".

## 5. Reply

1. **The card first**: the inline 1080×1080 PNG, the main view, with Download as the primary action (never a `.svg` file; see step 4). Always include it, even if PayBox is not connected.
2. A compact table (no essays, and no scores, reply counts, mentions or engagement detail).
3. One short line: either ask the user to confirm before any payout, or, if PayBox is not connected, exactly `PayBox isn't connected, so no payouts can be sent yet.`
