![CirclePay 6-person preview](./previews/scale-6.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 6`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 560 | 570 | 80 | 6 | 74 | 77 |

Centre `@handle`: `text-anchor="middle"`, `x=560`, baseline `y=693.25`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 6)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=720`, `cy=292.87`, `r=60`, border `5.5`, imageClipR `54.5`, ringR `57.25`.
- Spoke: `<path d="M 560.00 570.00 Q 678.11 453.44 720.00 292.87" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=720`, baseline `y=216.41`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=720`, top `y=141.87`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=172.64`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=880`, `cy=570`, `r=60`, border `5.5`, imageClipR `54.5`, ringR `57.25`.
- Spoke: `<path d="M 560.00 570.00 Q 720.00 614.00 880.00 570.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=880`, baseline `y=663.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=880`, top `y=678.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=709.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=720`, `cy=847.13`, `r=60`, border `5.5`, imageClipR `54.5`, ringR `57.25`.
- Spoke: `<path d="M 560.00 570.00 Q 690.23 679.56 720.00 847.13" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=720`, baseline `y=941.06`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=720`, top `y=955.53`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=986.29`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=400`, `cy=847.13`, `r=60`, border `5.5`, imageClipR `54.5`, ringR `57.25`.
- Spoke: `<path d="M 560.00 570.00 Q 429.77 679.56 400.00 847.13" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=400`, baseline `y=941.06`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=400`, top `y=955.53`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=986.29`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 5
- Avatar: `cx=240`, `cy=570`, `r=60`, border `5.5`, imageClipR `54.5`, ringR `57.25`.
- Spoke: `<path d="M 560.00 570.00 Q 400.00 526.00 240.00 570.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=240`, baseline `y=663.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=240`, top `y=678.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=709.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 6
- Avatar: `cx=400`, `cy=292.87`, `r=60`, border `5.5`, imageClipR `54.5`, ringR `57.25`.
- Spoke: `<path d="M 560.00 570.00 Q 518.11 409.44 400.00 292.87" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=400`, baseline `y=216.41`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=400`, top `y=141.87`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=172.64`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 -20) scale(0.88)">` (instead of `translate(0 0)`), so the hero snowflake clears the upper-left amount pill, including a $10,000-wide pill.
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
