![CirclePay 10-person preview](./previews/scale-10.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 10`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 560 | 570 | 80 | 6 | 74 | 77 |

Centre `@handle`: `text-anchor="middle"`, `x=560`, baseline `y=693.25`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 10)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=658.89`, `cy=265.66`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 651.29 431.43 658.89 265.66" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=658.89`, baseline `y=201.20`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=658.89`, top `y=126.66`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=157.43`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=818.89`, `cy=381.91`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 715.31 511.55 818.89 381.91" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=818.89`, baseline `y=317.44`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=818.89`, top `y=242.91`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=273.67`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=880`, `cy=570`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 720.00 614.00 880.00 570.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=880`, baseline `y=651.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=880`, top `y=666.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=697.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=818.89`, `cy=758.09`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 723.53 617.12 818.89 758.09" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=818.89`, baseline `y=840.03`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=818.89`, top `y=854.49`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=885.26`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 5
- Avatar: `cx=658.89`, `cy=874.34`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 691.23 695.59 658.89 874.34" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=658.89`, baseline `y=956.27`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=658.89`, top `y=970.74`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=1001.50`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 6
- Avatar: `cx=461.11`, `cy=874.34`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 428.77 695.59 461.11 874.34" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=461.11`, baseline `y=956.27`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=461.11`, top `y=970.74`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=1001.50`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 7
- Avatar: `cx=301.11`, `cy=758.09`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 396.47 617.12 301.11 758.09" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=301.11`, baseline `y=840.03`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=301.11`, top `y=854.49`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=885.26`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 8
- Avatar: `cx=240`, `cy=570`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 400.00 526.00 240.00 570.00" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=240`, baseline `y=651.94`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=240`, top `y=666.40`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=697.16`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 9
- Avatar: `cx=301.11`, `cy=381.91`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 456.42 440.36 301.11 381.91" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=301.11`, baseline `y=317.44`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=301.11`, top `y=242.91`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=273.67`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 10
- Avatar: `cx=461.11`, `cy=265.66`, `r=48`, border `5.5`, imageClipR `42.5`, ringR `45.25`.
- Spoke: `<path d="M 560.00 570.00 Q 552.40 404.23 461.11 265.66" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=461.11`, baseline `y=201.20`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=461.11`, top `y=126.66`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=157.43`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 -20) scale(0.88)">` (instead of `translate(0 0)`), so the hero snowflake clears the upper-left amount pill, including a $10,000-wide pill.
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
