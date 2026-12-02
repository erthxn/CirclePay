![CirclePay 3-person preview](./previews/scale-3.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 3`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 539.75 | 542.55 | 95.55 | 6 | 89.55 | 92.55 |

Centre `@handle`: `text-anchor="middle"`, `x=539.75`, baseline `y=681.35`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 3)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=539.75`, `cy=224.8`, `r=75.85`, border `5.5`, imageClipR `70.35`, ringR `73.1`.
- Spoke: `<path d="M 539.75 542.55 Q 583.75 383.67 539.75 224.80" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=539.75`, baseline `y=132.49`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=539.75`, top `y=57.95`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=88.71`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=826.55`, `cy=728.2`, `r=75.85`, border `5.5`, imageClipR `70.35`, ringR `73.1`.
- Spoke: `<path d="M 539.75 542.55 Q 714.67 586.69 826.55 728.20" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=826.55`, baseline `y=837.99`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=826.55`, top `y=852.45`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=883.21`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=252.9`, `cy=728.15`, `r=75.85`, border `5.5`, imageClipR `70.35`, ringR `73.1`.
- Spoke: `<path d="M 539.75 542.55 Q 364.82 586.65 252.90 728.15" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=252.9`, baseline `y=837.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=252.9`, top `y=852.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=883.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(396 58) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 0)">` (unchanged).
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
