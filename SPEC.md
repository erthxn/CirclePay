# CirclePay Spec

The single source of truth. Every agent (Grok, Claude, ChatGPT, Grok Bot) follows it exactly so the output is identical.

## Inputs

| Input | Rule |
|---|---|
| `@handle` | Required. The X account whose replies get paid (1–15 chars: `A–Z a–z 0–9 _`). Called the **owner**. |
| `people` | Integer `1–10`. Default `5`. |
| `pool_usd` | Optional, `$1–$10,000`. If omitted: rank only, no amounts, no payouts. |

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
    return raw                               # cents; show as $1,234.50
```

Example: pool `$20`, scores `10, 6, 4` → `$7.61, $6.70, $5.69`.

## 3. Verify PayBox, then prepare payouts

1. For each ranked person, extract the wallet address or PayBox link they posted in their replies.
2. Check each recipient's PayBox connection status (paybox.sh).
3. Flag every person with no wallet or an unconnected wallet. Never pay them: ask the user to drop them (re-rank and re-split the remaining people) or cancel.
4. Show a table: rank, `@handle`, score, wallet, PayBox status, amount.
5. **Never execute a transfer without the user's explicit confirmation of the final table.**

## 4. Card

Always return the card as one self-contained SVG (inline code block or file) after the table. Use the final amounts. Embed each avatar as a base64 `data:image/jpeg` URI (use the 400×400 X avatar); fall back to its URL. Every card includes the bottom-right footer specified below: the white Eclipse Loop logo followed by `CirclePay.site`.

**Canvas:** 1080×1080, `viewBox="0 0 1080 1080"`, card clip `rx="76"`. Pure vector. No filters, blur, glow or shadows. Spokes `#fff` at 70% opacity; avatar ring `#fff`; avatar backing `#1a1236`.

**Fonts:** `Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif`, `text-anchor="middle"`.

**Background:** linear gradient `(0,0)→(1080,1080)` `#7347ed` 0%, `#4b31b8` 48%, `#1a1335` 100%, then a radial wash `cx=12% cy=10% r=62%` from `#7347ed` to `#7347ed` at 0 opacity.

**Layout:** the owner is the centre avatar; recipients sit on a single ring in rank order, **clockwise**. Spokes run from the centre to each recipient, drawn under the avatars. `r` is the outer radius including the border; the image is clipped to `r − border`, the ring is a circle of radius `r − border/2`, `stroke-width = border`.

| N | Centre `cx, cy, r` (border) | Recipients `cx, cy, r` (border 5.5), rank 1 → N |
|---|---|---|
| 1 | `471, 521, 209.5` (7) | `703, 295, 82.25`; labels to the right, left edge `x=814` |
| 2 | `539.7, 520.15, 106.8` (6) | `871.6, 539.7, 84.25` · `207.85, 539.75, 84.25` |
| 3 | `539.75, 542.55, 95.55` (6) | `539.75, 224.8, 75.85` · `826.55, 728.2, 75.85` · `252.9, 728.15, 75.85` |
| 4 | `539.75, 520.1, 90` (6) | `787.25, 286.7, 73.05` · `787.2, 787.25, 73.05` · `292.25, 787.25, 73.05` · `292.3, 286.6, 73.05` |
| 5 | `539.75, 531.3, 87.15` (6) | `539.7, 185.4, 67.4` · `882.85, 432.9, 67.4` · `750.65, 843.45, 67.4` · `328.8, 843.45, 67.4` · `196.7, 432.9, 67.4` |
| 6–10 | `560, 570, 80` (6) | angle `a_k = a0 + 360·k/N` (k = 0…N−1), position `(560 + 320·cos a_k, 570 + 320·sin a_k)`; `a0 = −90°` if N odd, `−90° + 180°/N` if N even; `r` = 60, 56, 53, 50, 48 for N = 6, 7, 8, 9, 10 |

**Spokes (N ≥ 2):** quadratic curve `M centre Q ctrl recipient`. `ctrl = midpoint + (cos(θ+90°), sin(θ+90°))·off`, where `θ = atan2(Δy, Δx)` from the centre to the recipient. `off = 44`. For a recipient lower than `centre_y + 80`: `off = 58`, and negate it if the recipient is right of the centre. For N ≥ 6, if a lower spoke crosses the centre label box, raise `off` by 14 until it clears. N = 1 has no spoke.

**Labels** (Inter, `y` = baseline):
- Centre `@handle`: 32px / 700, letter-spacing −0.64, white, centred under the avatar. Line top = `cy + r + 14`. (N = 1: 40px / 700, ls −0.8, line top `786`, centred at `x=471`.)
- Recipient `@handle`: 24px / 600, ls −0.36, white. Pill: height 42.6, `rx` 21.3, fill `#fff`; amount 26px / 700, ls −0.52, fill `#111116`, centred in the pill. Pill width ≈ `40 + 16` per digit or `$` (`10.5` for "1", `7` for `.` or `,`).
- Recipient above the centre (`cy < centre_y − 40`): stack is pill on top, `@handle` under it, ending 12px above the avatar. Otherwise: `@handle` 12px below the avatar, pill 10px under it. Handle line height 26.4.
- Baseline = line top + line height/2 + 0.364·font-size.
- N = 1: recipient `@handle` 32px / 600 at `x=814`, line top 244 (left-aligned); pill under it at `y = 293.2`, height 50.5, amount 30px / 700, padding 24.
- No `pool_usd`: drop the pills, keep the handles.

**Site footer (required on every card):** Paint the white Eclipse Loop logo and `CirclePay.site` once, as the last elements inside the card clip, right-aligned in the bottom-right corner, just to the left of the half-cropped snowflake. The logo sits immediately to the left of the text (about 10px gap), vertically centred on the text's cap height. Exact nodes:

```svg
<text x="952" y="1048" text-anchor="end" fill="rgba(236,230,252,0.62)" font-family="Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="20" font-weight="500" letter-spacing="0.6">CirclePay.site</text>
<g transform="translate(704 1029) scale(0.465) translate(-6.75 -5.85)" fill="#fff" fill-opacity="0.92" fill-rule="evenodd"><path d="M6.75 31.65A25.8 25.8 0 1 0 58.35 31.65A25.8 25.8 0 1 0 6.75 31.65ZM26.316 28.505A12.15 12.15 0 1 0 50.616 28.505A12.15 12.15 0 1 0 26.316 28.505Z"/></g>
```

- The string is exactly `CirclePay.site` (capital C and P). No scheme, no `@`, no extra words.
- Right-aligned: `x="952"`, `text-anchor="end"`. Baseline `y="1048"`, close to the bottom edge and still inside the `rx="76"` clip. The right edge sits cleanly just to the left of the half-cropped bottom-right snowflake (`translate(1040 1040) scale(0.8)`), with breathing room and no overlap.
- **Eclipse Loop logo (required, white only):** the logo is the monochrome ring-with-an-offset-hole mark (outer circle r 25.8 at 32.55,31.65 and inner circle r 12.15 at 38.466,28.505, `fill-rule="evenodd"`). Paint it exactly as the node above: 24×24px, `x` ≈ 704–728, `y` ≈ 1029–1053, immediately left of `CirclePay.site`, plain white (`#fff` at 92% opacity) on the purple card. Never colored, tinted, gradient-filled, outlined, glowing or shadowed; never replaced with another mark. If the text renders wider than expected, shift the logo left so a ~10px gap remains; keep the logo and text on one baseline row. It must not touch the text, the snowflake, or any handle, pill, spoke, or avatar.
- Same crisp sans-serif stack as the rest of the card. 20px, weight 500, slight positive tracking. No filter, blur, shadow, or stroke.
- Fill is a muted ice tint (`#ECE6FC` at 62% opacity), in the same white/ice family as the spokes and snowflakes, quiet on the dark bottom of the gradient.
- It must not overlap any `@handle`, amount pill, spoke, avatar, or the bottom-right half-cropped snowflake. Do not move the snowflake or the footer to dodge each other. Handles, pills, and spokes stay above the footer band (nothing of them below `y="1024"`).

**Winter decoration (locked, identical on every card):** two faceted gold stars and the official white PayBox cube hanging on strings, two full 6-point white snowflakes, one large 6-point white snowflake half-cropped in the bottom-right corner. Paste this verbatim right after the background rects:

```svg
<defs>
  <path id="cp-arm" d="M0 0V-100M0-58l-25.98-15M0-58l25.98-15M0-30l-12.99-7.5M0-30l12.99-7.5"/>
  <g id="cp-sf" fill="none" stroke-linecap="round" stroke-linejoin="round">
    <use href="#cp-arm"/><use href="#cp-arm" transform="rotate(60)"/><use href="#cp-arm" transform="rotate(120)"/>
    <use href="#cp-arm" transform="rotate(180)"/><use href="#cp-arm" transform="rotate(240)"/><use href="#cp-arm" transform="rotate(300)"/>
    <path d="M0-10L8.66-5V5L0 10L-8.66 5V-5Z"/>
  </g>
</defs>
<g class="cp-tl" transform="translate(0 0)"><!-- top-left cluster: gold stars, PayBox cube, 2 snowflakes -->
<!-- gold stars on strings -->
<line x1="100" y1="0" x2="100" y2="150" stroke="rgba(255,255,255,0.45)" stroke-width="2.5"/>
<circle cx="100" cy="150" r="4.5" fill="#fff" opacity="0.85"/>
<path d="M100 153.28L109.43 176.65L134.44 178.70L115.42 195.10L121.32 219.70L100 206.58L78.68 219.70L84.58 195.10L65.56 178.70L90.57 176.65Z" fill="#F5C85B"/>
<path d="M100 153.28L109.43 176.65L100 188.54ZM65.56 178.70L90.57 176.65L100 188.54Z" fill="#FFE08A"/>
<path d="M134.44 178.70L115.42 195.10L100 188.54ZM78.68 219.70L84.58 195.10L100 188.54Z" fill="#E3AE3A"/>
<path d="M121.32 219.70L100 206.58L100 188.54Z" fill="#D9A12E"/>
<line x1="168" y1="0" x2="168" y2="58" stroke="rgba(255,255,255,0.45)" stroke-width="2"/>
<circle cx="168" cy="58" r="3.4" fill="#fff" opacity="0.85"/>
<path d="M168 60L173.75 74.25L189 75.50L177.40 85.50L181 100.50L168 92.50L155 100.50L158.60 85.50L147 75.50L162.25 74.25Z" fill="#F5C85B"/>
<path d="M168 60L173.75 74.25L168 81.50ZM147 75.50L162.25 74.25L168 81.50Z" fill="#FFE08A"/>
<path d="M189 75.50L177.40 85.50L168 81.50ZM155 100.50L158.60 85.50L168 81.50Z" fill="#E3AE3A"/>
<path d="M181 100.50L168 92.50L168 81.50Z" fill="#D9A12E"/>
<!-- PayBox cube on string -->
<line x1="236" y1="0" x2="236" y2="102" stroke="rgba(255,255,255,0.45)" stroke-width="2.3"/>
<circle cx="236" cy="102" r="4.2" fill="#fff" opacity="0.85"/>
<g transform="translate(206.99 105) scale(0.67665)" fill="#fff">
  <path d="M85.74,25.18v46.55l-27.48-15.86c-8.62-4.98-13.93-14.18-13.93-24.13V0l40.32,23.28c.68.39,1.09,1.11,1.09,1.9Z"/>
  <path d="M84.29,74.26l-40.32,23.28c-.68.39-1.52.39-2.19,0L1.45,74.26l27.49-15.87c8.62-4.98,19.25-4.98,27.87,0l27.48,15.86Z"/>
  <path d="M41.42,0v31.73c0,9.96-5.31,19.16-13.93,24.14L0,71.73V25.18c0-.79.42-1.5,1.09-1.9L41.42,0Z"/>
</g>
<!-- snowflakes: hero + mid -->
<use href="#cp-sf" transform="translate(348 128) scale(0.54)" stroke="rgba(255,255,255,0.9)" stroke-width="3.981"/>
<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>
</g>
<!-- bottom-right snowflake, half-cropped by the card clip -->
<use href="#cp-sf" transform="translate(1040 1040) scale(0.8)" stroke="rgba(255,255,255,0.9)" stroke-width="3.125"/>
```

Per card:
- Mid snowflake `translate(x y)`: N = 1–2 → `434 64`; N = 3 → `396 58`; N ≥ 5 → `386 54`.
- N = 4: set the `cp-tl` group to `transform="translate(0 -40) scale(0.85)"` and use `386 54`, so nothing touches the top labels.

**File skeleton:**

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1080 1080" width="1080" height="1080" fill="none" role="img" aria-label="CirclePay: N people">
  <defs>
    <linearGradient id="bg" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="1080" y2="1080"><stop offset="0" stop-color="#7347ed"/><stop offset=".48" stop-color="#4b31b8"/><stop offset="1" stop-color="#1a1335"/></linearGradient>
    <radialGradient id="wash" cx="12%" cy="10%" r="62%"><stop offset="0" stop-color="#7347ed"/><stop offset="1" stop-color="#7347ed" stop-opacity="0"/></radialGradient>
    <clipPath id="card"><rect width="1080" height="1080" rx="76"/></clipPath>
  </defs>
  <g clip-path="url(#card)">
    <rect width="1080" height="1080" fill="url(#bg)"/>
    <rect width="1080" height="1080" fill="url(#wash)"/>
    <!-- winter decoration snippet -->
    <!-- spokes, then each recipient: avatar (clipPath + backing circle + image + ring), labels; centre avatar and label last -->
    <text x="952" y="1048" text-anchor="end" fill="rgba(236,230,252,0.62)" font-family="Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="20" font-weight="500" letter-spacing="0.6">CirclePay.site</text>
    <g transform="translate(704 1029) scale(0.465) translate(-6.75 -5.85)" fill="#fff" fill-opacity="0.92" fill-rule="evenodd"><path d="M6.75 31.65A25.8 25.8 0 1 0 58.35 31.65A25.8 25.8 0 1 0 6.75 31.65ZM26.316 28.505A12.15 12.15 0 1 0 50.616 28.505A12.15 12.15 0 1 0 26.316 28.505Z"/></g>
  </g>
</svg>
```

## 5. Reply

1. The table (step 3). 2. The card. 3. One line asking the user to confirm before any payout.
