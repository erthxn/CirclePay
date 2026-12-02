# CirclePay card: shared base (`BASE.md`)

Shared rules for every CirclePay card. Per-number files (`scale-1.md` … `scale-10.md`) hold only the pre-computed coordinates for one `people` value and link here instead of repeating this. Read this file + ONLY the one `scale-<N>.md` that matches `people = N`. Do not open the other nine.

Always say **reward** (never "winners") in any text on or around the card.

## 1. Output

> **HARD RULE: PNG-only output.** The card is built as **one self-contained pure 1080×1080 SVG**, then rendered/exported to a **high-resolution 1080×1080 PNG**. The PNG is shown **inline in chat as the main view**, with **Download** as the primary action. **NEVER deliver a downloadable `.svg` file** (iOS Safari opens `.svg` downloads as raw XML text instead of an image) and **never lead with a raw SVG code block**. The SVG is only the build step; the user only ever receives the PNG.

Self-contained means **zero external fetches**: no web fonts, no external images, no CDN, no remote SVG. All decoration (gold stars, PayBox cube, snowflakes) and the Eclipse Loop logo are inline SVG, pasted verbatim from §4 and §5 of this file. Avatars are embedded as base64 `data:image/jpeg` URIs.

> **HARD RULE: PayBox-only wallet resolution.** Wallets come only from a real PayBox connection (PayBox MCP / API, e.g. `resolve_username`). Never search or scrape X posts, replies, bios or web results for wallet addresses or `paybox.sh` links. See `SPEC.md` §3.
>
> **ALWAYS render the 1080×1080 PNG card**, even when PayBox is not connected. Never skip the graphic. If PayBox is not connected, still show the full PNG card first and add only this short line below it: `PayBox isn't connected, so no payouts can be sent yet.` Only the payout is skipped — never the card.
>
> **Minimal text, graphics first.** Lead with the rendered PNG, then a compact table, then one short line. No scoring essays, no methodology paragraphs, no filler text.

## 2. Canvas, grid and locking

- `1080×1080`, `viewBox="0 0 1080 1080"`, `width="1080" height="1080"`, card clip `<rect width="1080" height="1080" rx="76"/>`.
- Pure vector. **No filters, blur, glow or shadows.**
- **Grid-locked positions.** Every `cx, cy, r, x, y` in a `scale-<N>.md` file is exact on this 1080×1080 grid. Copy it verbatim. Do not round, re-centre, re-space, scale, rotate, nudge or "improve" any coordinate, angle or spoke by even 1px.
- Spokes `#fff` at 70% opacity; avatar ring `#fff`; avatar backing `#1a1236`.
- `r` is the outer radius including the border. The image is clipped to `imageClipR = r − border`; the ring is a circle of `ringR = r − border/2` with `stroke-width = border`.

## 3. Background (verbatim)

```svg
<defs>
  <linearGradient id="bg" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="1080" y2="1080"><stop offset="0" stop-color="#7347ed"/><stop offset=".48" stop-color="#4b31b8"/><stop offset="1" stop-color="#1a1335"/></linearGradient>
  <radialGradient id="wash" cx="12%" cy="10%" r="62%"><stop offset="0" stop-color="#7347ed"/><stop offset="1" stop-color="#7347ed" stop-opacity="0"/></radialGradient>
  <clipPath id="card"><rect width="1080" height="1080" rx="76"/></clipPath>
</defs>
<g clip-path="url(#card)">
  <rect width="1080" height="1080" fill="url(#bg)"/>
  <rect width="1080" height="1080" fill="url(#wash)"/>
```

Linear gradient `(0,0)→(1080,1080)`: `#7347ed` 0%, `#4b31b8` 48%, `#1a1335` 100%. Then the radial wash `cx=12% cy=10% r=62%` from `#7347ed` to `#7347ed` at 0 opacity.

## 4. Font specification (strict, do not deviate)

`font-family` is exactly (every text node, no exceptions):

```
Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif
```

**Do NOT bump weights, do NOT use bold/800/900, do NOT add stroke, text-shadow, or faux-bold.** A past Grok render came out too bold because it improvised weights. Use exactly these values:

| Role | font-size | font-weight | letter-spacing | fill | text-anchor |
|---|---|---|---|---|---|
| Centre `@handle` (N = 2–10) | 32 | 700 | -0.64 | `#fff` | `middle` |
| Centre `@handle` (N = 1 only) | 40 | 700 | -0.8 | `#fff` | `middle` |
| Recipient `@handle` (N = 2–10) | 24 | 600 | -0.36 | `#fff` | `middle` |
| Recipient `@handle` (N = 1 only) | 32 | 600 | -0.48 | `#fff` | `start` |
| Amount in pill (N = 2–10) | 26 | 700 | -0.52 | `#111116` | `middle` |
| Amount in pill (N = 1 only) | 30 | 700 | -0.6 | `#111116` | `middle` |
| Footer `CirclePay.site` | 20 | 500 | 0.6 | `rgba(236,230,252,0.62)` | `end` |

`y` is always the text **baseline**. Baseline = line top + line height/2 + 0.364·font-size; the per-number files already give the final baseline.

## 5. Labels and pills (shared rules)

- Recipient above the centre (`cy < centre_cy − 40`): stack is pill on top, `@handle` under it, ending 12px above the avatar. Otherwise: `@handle` 12px below the avatar, pill 10px under it. Handle line height 26.4.
- Pill: height 42.6, `rx` 21.3, `fill="#fff"` (N = 1: height 50.5, `rx` 25.25). Amount text centred in the pill, baseline = pill top + height/2 + 0.364·font-size.
- **Pill width** `w = 40 + Σ(char width) − 0.5 × len(amount)`, where char width = `10.5` for `1`, `7` for `.` or `,`, otherwise `16` (digits and `$`). N = 1: `w = (that) × 30/26 + 8`. Pill `x = cx − w/2` (N = 1: `x = 814`).
- Amounts always sum to `pool_usd` to the cent. **Whole-dollar format:** drop `.00` on exact whole-dollar amounts (`$10,000` not `$10,000.00`, `$50` not `$50.00`, `$100` not `$100.00`). Keep two decimal places whenever cents are non-zero (`$12.38`, `$1,601.48`, `$7.61`). Use a thousands comma (`$1,234.50`). Same format in the table, the pills, and the confirmation line.
- No `pool_usd`: drop the pills, keep the handles.
- Handles, pills and spokes stay above the footer band: nothing of them below `y = 1024`.

## 6. Spokes (N ≥ 2)

Quadratic curve `M centre Q ctrl recipient`, stroke `#fff`, `stroke-opacity="0.7"`, `stroke-width="10"`, `stroke-linecap="round"`, `fill="none"`, drawn **under** the avatars. `ctrl = midpoint + (cos(θ+90°), sin(θ+90°))·off`, `θ = atan2(Δy, Δx)` centre→recipient, `off = 44`; for a recipient lower than `centre_y + 80`, `off = 58`, negated if the recipient is right of the centre; for N ≥ 6, if a lower spoke crosses the centre label box, raise `off` by 14 until it clears. N = 1 has no spoke. **The finished `M … Q …` path for every recipient is already given in each `scale-<N>.md`. Use it as written; do not recompute.**

## 7. Ring formula reference (N = 6–10)

The per-number files for N = 6–10 already contain the results. Reference only:

- Centre `(560, 570)`, outer `r = 80`, border 6.
- Ring radius `320`: recipient `k` (0 … N−1) at `(560 + 320·cos a_k, 570 + 320·sin a_k)`, `a_k = a0 + 360·k/N`, `a0 = −90°` if N odd, `−90° + 180°/N` if N even. Rank 1 is `k = 0`, clockwise.
- Recipient outer `r` = 60, 56, 53, 50, 48 for N = 6, 7, 8, 9, 10; border 5.5.

N = 1–5 use the hand-measured values in their own files (not this formula).

## 8. Winter decoration (locked, identical on every card, self-contained)

Two faceted gold stars and the official white PayBox cube hanging on strings, two full 6-point white snowflakes, one large 6-point white snowflake half-cropped in the bottom-right corner. Paste verbatim right after the background rects. Only two things vary per card, both stated in the `scale-<N>.md`: the mid snowflake `translate(x y)` (the `translate(386 54)` below) and, for some N, the `cp-tl` group transform.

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

Defaults for the mid snowflake `translate(x y)`: N = 1–2 → `434 64`; N = 3 → `396 58`; N = 4 and N ≥ 5 → `386 54`.

`cp-tl` group `transform` (do not invent others):

| N | `transform` | Why |
|---|---|---|
| 1, 2, 3, 5, 7 | `translate(0 0)` | default |
| 4 | `translate(0 -40) scale(0.85)` | clears the high top labels |
| 6, 8, 9, 10 | `translate(0 -20) scale(0.88)` | clears the hero snowflake (`translate(348 128) scale(0.54)`) from the upper-left amount pill, including a `$10,000`-wide pill. N = 7 does not need this — its upper-left pill sits lower. |


## 9. Site footer (required on every card)

Paint the white Eclipse Loop logo and `CirclePay.site` once, as the **last elements inside the card clip**, right-aligned in the bottom-right corner, just left of the half-cropped snowflake. Exact nodes:

```svg
<text x="952" y="1048" text-anchor="end" fill="rgba(236,230,252,0.62)" font-family="Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="20" font-weight="500" letter-spacing="0.6">CirclePay.site</text>
<g transform="translate(781 1029) scale(0.465) translate(-6.75 -5.85)" fill="#fff" fill-opacity="0.92" fill-rule="evenodd"><path d="M6.75 31.65A25.8 25.8 0 1 0 58.35 31.65A25.8 25.8 0 1 0 6.75 31.65ZM26.316 28.505A12.15 12.15 0 1 0 50.616 28.505A12.15 12.15 0 1 0 26.316 28.505Z"/></g>
```

- The string is exactly `CirclePay.site` (capital C and P). No scheme, no `@`, no extra words.
- The logo `translate(781 1029)` places the 24×24 Eclipse Loop so its right edge sits at `x=805`, ~10px left of `CirclePay.site` (the text is `text-anchor="end"` at `x=952`, Inter 20px / 500 / `letter-spacing="0.6"`, and begins at ≈815). Do not use the older `translate(704 1029)` value — that left an oversized gap.
- The logo is the monochrome ring-with-an-offset-hole mark (outer circle r 25.8 at 32.55,31.65; inner circle r 12.15 at 38.466,28.505; `fill-rule="evenodd"`), plain white (`#fff` at 92%). Never colored, tinted, gradient-filled, outlined, glowing or shadowed; never replaced with another mark.
- No filter, blur, shadow or stroke on either node. It must not overlap any handle, pill, spoke, avatar, or the bottom-right snowflake. Do not move the snowflake or the footer to dodge each other.

## 10. Avatar node (repeat per person)

`r` outer, `b` border (centre 6, recipients 5.5; centre N = 1 uses 7). Use the exact `cx, cy, r` from the scale file.

```svg
<clipPath id="av{i}"><circle cx="{cx}" cy="{cy}" r="{r−b}"/></clipPath>
<circle cx="{cx}" cy="{cy}" r="{r−b}" fill="#1a1236"/>
<image href="data:image/jpeg;base64,{AVATAR_400x400}" x="{cx−(r−b)}" y="{cy−(r−b)}" width="{2·(r−b)}" height="{2·(r−b)}" clip-path="url(#av{i})" preserveAspectRatio="xMidYMid slice"/>
<circle cx="{cx}" cy="{cy}" r="{r−b/2}" fill="none" stroke="#fff" stroke-width="{b}"/>
```

Pill + handle node (N ≥ 2):

```svg
<text x="{cx}" y="{handle_baseline}" font-family="Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="24" font-weight="600" letter-spacing="-0.36" fill="#fff" text-anchor="middle">@{handle}</text>
<rect x="{cx − w/2}" y="{pill_top}" width="{w}" height="42.6" rx="21.3" fill="#fff"/>
<text x="{cx}" y="{amount_baseline}" font-family="Inter,-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="26" font-weight="700" letter-spacing="-0.52" fill="#111116" text-anchor="middle">{$amount}</text>
```

## 11. Text-only template skeleton (code only, no avatars): read this first

Confirm the layout, assets and positioning against this skeleton **before** rendering. This skeleton is code only (no avatar images). The visual target is the preview image that opens line 1 of your `scale-<N>.md`; check the skeleton against that image and its coordinates. The layer order is fixed: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1080 1080" width="1080" height="1080" fill="none" role="img" aria-label="CirclePay: N people">
  <defs>
    <linearGradient id="bg" .../>              <!-- §3 verbatim -->
    <radialGradient id="wash" .../>            <!-- §3 verbatim -->
    <clipPath id="card"><rect width="1080" height="1080" rx="76"/></clipPath>
  </defs>
  <g clip-path="url(#card)">
    <rect width="1080" height="1080" fill="url(#bg)"/>         <!-- 1. bg -->
    <rect width="1080" height="1080" fill="url(#wash)"/>       <!-- 2. wash -->
    <!-- 3. winter decoration: §8 verbatim, mid snowflake + cp-tl per scale-N.md -->
    <!-- 4. spokes: N paths "M … Q …" from scale-N.md (none for N = 1) -->
    <!-- 5. recipients rank 1..N: avatar node + @handle + pill (scale-N.md) -->
    <!-- 6. centre: owner avatar node + @handle (scale-N.md) -->
    <!-- 7. footer: §9 text + logo, last -->
  </g>
</svg>
```

Checklist before rendering: canvas `1080×1080` ✔ · fonts exactly §4 (no extra bold) ✔ · every coordinate copied from `scale-<N>.md` ✔ · decoration §8 verbatim ✔ · footer §9 last ✔ · zero external fetches ✔ · the word "reward", never "winners" ✔.
