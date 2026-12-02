![CirclePay 8-person preview](./previews/scale-8.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 8`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 560 | 570 | 80 | 6 | 74 | 77 |

Centre `@handle`: `text-anchor="middle"`, `x=560`, baseline `y=693.25`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 8)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=682.46`, `cy=274.36`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 661.88 439.02 682.46 274.36" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=682.46`, baseline `y=204.89`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=682.46`, top `y=130.36`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=161.12`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=855.64`, `cy=447.54`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 724.66 549.42 855.64 447.54" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=855.64`, baseline `y=378.08`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=855.64`, top `y=303.54`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=334.31`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=855.64`, `cy=692.46`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 730.02 577.64 855.64 692.46" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=855.64`, baseline `y=779.39`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=855.64`, top `y=793.86`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=824.62`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=682.46`, `cy=865.64`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 687.75 690.27 682.46 865.64" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=682.46`, baseline `y=952.58`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=682.46`, top `y=967.04`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=997.81`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 5
- Avatar: `cx=437.54`, `cy=865.64`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 432.25 690.27 437.54 865.64" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=437.54`, baseline `y=952.58`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=437.54`, top `y=967.04`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=997.81`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 6
- Avatar: `cx=264.36`, `cy=692.46`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 389.98 577.64 264.36 692.46" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=264.36`, baseline `y=779.39`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=264.36`, top `y=793.86`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=824.62`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 7
- Avatar: `cx=264.36`, `cy=447.54`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 429.02 468.12 264.36 447.54" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=264.36`, baseline `y=378.08`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=264.36`, top `y=303.54`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=334.31`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 8
- Avatar: `cx=437.54`, `cy=274.36`, `r=53`, border `5.5`, imageClipR `47.5`, ringR `50.25`.
- Spoke: `<path d="M 560.00 570.00 Q 539.42 405.34 437.54 274.36" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=437.54`, baseline `y=204.89`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=437.54`, top `y=130.36`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=161.12`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 -20) scale(0.88)">` (instead of `translate(0 0)`), so the hero snowflake clears the upper-left amount pill, including a $10,000-wide pill.
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
