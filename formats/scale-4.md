![CirclePay 4-person preview](./previews/scale-4.png)

## Reference coordinates (secondary)

Read ONLY this file + [`BASE.md`](./BASE.md) when `people = 4`. Do not read any other `scale-*.md`. The image above is the target; match it exactly. Canvas, fonts, background, decoration, footer and shared rules live in [`BASE.md`](./BASE.md). Every number below is pre-computed: no trigonometry, no rounding, no nudging. Copy them verbatim.

## Centre (the owner)

| cx | cy | r (outer) | border | imageClipR (`r − border`) | ringR (`r − border/2`) |
|---|---|---|---|---|---|
| 539.75 | 520.1 | 90 | 6 | 84 | 87 |

Centre `@handle`: `text-anchor="middle"`, `x=539.75`, baseline `y=653.35`, `font-size=32`, `font-weight=700`, `letter-spacing=-0.64`, `fill=#fff`.

## Recipients (rank 1 → 4)

Clockwise from rank 1. Draw all spokes first (under the avatars), then the recipients, then the centre.

Recipient avatar: border `5.5`, ring `stroke-width=5.5`.

### Rank 1
- Avatar: `cx=787.25`, `cy=286.7`, `r=73.05`, border `5.5`, imageClipR `67.55`, ringR `70.3`.
- Spoke: `<path d="M 539.75 520.10 Q 693.69 435.41 787.25 286.70" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=787.25`, baseline `y=197.19`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=787.25`, top `y=122.65`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=153.41`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 2
- Avatar: `cx=787.2`, `cy=787.25`, `r=73.05`, border `5.5`, imageClipR `67.55`, ringR `70.3`.
- Spoke: `<path d="M 539.75 520.10 Q 706.03 614.26 787.20 787.25" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=787.2`, baseline `y=894.24`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=787.2`, top `y=908.70`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=939.46`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 3
- Avatar: `cx=292.25`, `cy=787.25`, `r=73.05`, border `5.5`, imageClipR `67.55`, ringR `70.3`.
- Spoke: `<path d="M 539.75 520.10 Q 373.45 614.26 292.25 787.25" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (below avatar): `text-anchor="middle"`, `x=292.25`, baseline `y=894.24`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (below the handle): centred on `x=292.25`, top `y=908.70`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=939.46`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

### Rank 4
- Avatar: `cx=292.3`, `cy=286.6`, `r=73.05`, border `5.5`, imageClipR `67.55`, ringR `70.3`.
- Spoke: `<path d="M 539.75 520.10 Q 446.22 371.35 292.30 286.60" fill="none" stroke="#fff" stroke-opacity="0.7" stroke-width="10" stroke-linecap="round"/>`
- `@handle` (above avatar): `text-anchor="middle"`, `x=292.3`, baseline `y=197.09`, `font-size=24`, `font-weight=600`, `letter-spacing=-0.36`, `fill=#fff`.
- Amount pill (above the handle): centred on `x=292.3`, top `y=122.55`, `height=42.6`, `rx=21.3`, `fill=#fff`; amount text baseline `y=153.31`, `font-size=26`, `font-weight=700`, `letter-spacing=-0.52`, `fill=#111116`, `text-anchor="middle"`. Pill `x = cx − width/2` (width formula in BASE.md).

## Winter decoration for this card

- Mid snowflake: `<use href="#cp-sf" transform="translate(386 54) scale(0.32)" stroke="rgba(236,230,252,0.88)" stroke-width="5.625"/>`
- `cp-tl` group: `<g class="cp-tl" transform="translate(0 -40) scale(0.85)">` (instead of `translate(0 0)`), so nothing touches the top labels.
- Everything else in the decoration and the footer is verbatim from [`BASE.md`](./BASE.md).

Layer order: `bg` → `wash` → winter decoration → spokes → recipients → centre → footer.

No `pool_usd`: drop the pills, keep the handles at the positions above.
