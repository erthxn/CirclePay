![CirclePay 1-person preview](./previews/scale-1.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 1`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 471 | 521 | 209.5 | 7 | 202.5 | 206 |

Centre `@handle`: `text-anchor="middle"`, `x=471`, baseline `y=825.06`, `font-size=40`, `font-weight=700`, `letter-spacing=-0.8`, `fill=#fff`.

## Recipients (rank 1 → 1)

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=703`, `cy=295`, `r=82.25`, border `5.5`, imageClipR `76.75`, ringR `79.5`.
- `@handle`: left-aligned `text-anchor="start"`, `x=814`, baseline `y=273.25`, `font-size=32`, `font-weight=600`, `letter-spacing=-0.48`, `fill=#fff`.
- Amount pill: left edge `x=814`, top `y=293.20`, `height=50.5`, `rx=25.25`, `fill=#fff`; amount text `font-size=30`, `font-weight=700`, `letter-spacing=-0.6`, `fill=#111116`, `text-anchor="middle"` at pill centre x, baseline `y=329.37`. Pill width = `(40 + Σ char widths − 0.5·len) × 30/26 + 8` (see BASE.md pill width).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(434 64) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 0)">` (unchanged).
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
