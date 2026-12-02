![CirclePay 9-person preview](./previews/scale-9.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 9`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 560 | 570 | 80 | 6 | 74 | 77 |

Centre `@handle`: `text-anchor="middle"`, `x=560`, baseline `y=693.25`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 9)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=560`, `cy=250`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 604.00 410.00 560.00 250.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=560`, baseline `y=183.54`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=560`, top `y=109.00`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=139.76`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=765.69`, `cy=324.87`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 696.55 475.72 765.69 324.87" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=765.69`, baseline `y=258.40`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=765.69`, top `y=183.87`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=214.63`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=875.14`, `cy=514.43`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 725.21 585.55 875.14 514.43" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=875.14`, baseline `y=447.97`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=875.14`, top `y=373.43`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=404.20`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=837.13`, `cy=730`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 727.56 599.77 837.13 730.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=837.13`, baseline `y=813.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=837.13`, top `y=828.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=859.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 5
- Avatar: `cx=669.45`, `cy=870.7`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 682.38 695.73 669.45 870.70" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=669.45`, baseline `y=954.64`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=669.45`, top `y=969.10`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=999.87`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 6
- Avatar: `cx=450.55`, `cy=870.7`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 437.62 695.73 450.55 870.70" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=450.55`, baseline `y=954.64`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=450.55`, top `y=969.10`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=999.87`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 7
- Avatar: `cx=282.87`, `cy=730`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 392.44 599.77 282.87 730.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=282.87`, baseline `y=813.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=282.87`, top `y=828.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=859.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 8
- Avatar: `cx=244.86`, `cy=514.43`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 410.07 498.88 244.86 514.43" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=244.86`, baseline `y=447.97`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=244.86`, top `y=373.43`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=404.20`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 9
- Avatar: `cx=354.31`, `cy=324.87`, `r=50`, border `5.5`, imageClipR `44.5`, ringR `47.25`.
- Spoke: `<path d="M 560.00 570.00 Q 490.86 419.15 354.31 324.87" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=354.31`, baseline `y=258.40`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=354.31`, top `y=183.87`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=214.63`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 -20) scale(0.88)">` (instead of `translate(0 0)`), so the hero snowflake clears the upper-left amount pill, including a $10,000-wide pill.
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
