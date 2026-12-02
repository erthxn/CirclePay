![CirclePay 7-person preview](./previews/scale-7.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 7`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 560 | 570 | 80 | 6 | 74 | 77 |

Centre `@handle`: `text-anchor="middle"`, `x=560`, baseline `y=693.25`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 7)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=560`, `cy=250`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 604.00 410.00 560.00 250.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=560`, baseline `y=177.54`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=560`, top `y=103.00`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=133.76`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=810.19`, `cy=370.48`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 712.53 504.64 810.19 370.48" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=810.19`, baseline `y=298.02`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=810.19`, top `y=223.48`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=254.25`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=871.98`, `cy=641.21`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 706.20 648.50 871.98 641.21" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=871.98`, baseline `y=731.14`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=871.98`, top `y=745.61`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=776.37`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=698.84`, `cy=858.31`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 681.68 688.99 698.84 858.31" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=698.84`, baseline `y=948.25`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=698.84`, top `y=962.71`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=993.47`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 5
- Avatar: `cx=421.16`, `cy=858.31`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 438.32 688.99 421.16 858.31" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=421.16`, baseline `y=948.25`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=421.16`, top `y=962.71`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=993.47`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 6
- Avatar: `cx=248.02`, `cy=641.21`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 394.22 562.71 248.02 641.21" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=248.02`, baseline `y=731.14`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=248.02`, top `y=745.61`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=776.37`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 7
- Avatar: `cx=309.81`, `cy=370.48`, `r=56`, border `5.5`, imageClipR `50.5`, ringR `53.25`.
- Spoke: `<path d="M 560.00 570.00 Q 462.34 435.84 309.81 370.48" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=309.81`, baseline `y=298.02`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=309.81`, top `y=223.48`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=254.25`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 0)">` (unchanged).
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
