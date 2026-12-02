![CirclePay 5-person preview](./previews/scale-5.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 5`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 539.75 | 531.3 | 87.15 | 6 | 81.15 | 84.15 |

Centre `@handle`: `text-anchor="middle"`, `x=539.75`, baseline `y=661.70`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 5)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=539.7`, `cy=185.4`, `r=67.4`, border `5.5`, imageClipR `61.9`, ringR `64.65`.
- Spoke: `<path d="M 539.75 531.30 Q 583.72 358.34 539.70 185.40" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=539.7`, baseline `y=101.54`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=539.7`, top `y=27.00`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=57.76`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=882.85`, `cy=432.9`, `r=67.35`, border `5.5`, imageClipR `61.85`, ringR `64.6`.
- Spoke: `<path d="M 539.75 531.30 Q 723.43 524.39 882.85 432.90" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=882.85`, baseline `y=349.09`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=882.85`, top `y=274.55`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=305.31`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=750.65`, `cy=843.45`, `r=67.35`, border `5.5`, imageClipR `61.85`, ringR `64.6`.
- Spoke: `<path d="M 539.75 531.30 Q 693.26 654.90 750.65 843.45" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=750.65`, baseline `y=944.74`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=750.65`, top `y=959.20`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=989.96`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=328.8`, `cy=843.45`, `r=67.4`, border `5.5`, imageClipR `61.9`, ringR `64.65`.
- Spoke: `<path d="M 539.75 531.30 Q 386.22 654.90 328.80 843.45" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=328.8`, baseline `y=944.79`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=328.8`, top `y=959.25`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=990.01`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 5
- Avatar: `cx=196.7`, `cy=432.9`, `r=67.4`, border `5.5`, imageClipR `61.9`, ringR `64.65`.
- Spoke: `<path d="M 539.75 531.30 Q 380.36 439.81 196.70 432.90" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=196.7`, baseline `y=349.04`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=196.7`, top `y=274.50`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=305.26`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 0)">` (unchanged).
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
