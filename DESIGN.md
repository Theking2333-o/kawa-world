# Design: Kawa World (Airmail)

The visual world is **airmail stationery**, held to type, palette, density and one signature move. The controls stay standard web controls.

## Palette (oklch, light / dark)
- Paper (ground): `0.975 0.008 245` (onionskin blue-white) / `0.19 0.035 264` (postal navy)
- Card (their letters): `0.995 0.003 245` / `0.245 0.042 264`
- Mine (your letters): `0.925 0.032 258` / `0.32 0.075 262`
- Ink (text): `0.255 0.045 264` / `0.95 0.01 245`. Ink-2 (secondary): `0.45 0.05 262` / `0.77 0.035 252`
- Postal (header shell): `0.33 0.11 264` / `0.255 0.07 264`
- Airmail red: `0.53 0.2 25` / `0.56 0.2 25`. **Only for actions**: send, delete and wipe.
- Airmail blue: `0.42 0.15 264` / `0.55 0.15 264`, for links, stamps and the band.
- Alerts: tinted red ground with a full border (never a side bar).

## Type
- The system UI stack plus Arabic fallbacks (Geeza Pro, Noto Sans Arabic). One family throughout.
- Body 16px/1.45, title 17px/650, meta 12px with tabular numerals.
- Every letter and input uses `dir="auto"` with `unicode-bidi: plaintext`, so Arabic and English each flow correctly.

## Signature
- **Airmail band:** a 6px diagonal red/blue stripe under the postal header. This is the world's only ornament.
- **Postmark:** a ring with two cancel waves beside each letter's time. Its line shows the send state: dashed while sending, solid when sent, red and struck through when it failed.
- **"via Claude" stamp:** a dashed, small-caps cancel stamp on letters a Claude connector sent.

## Surfaces and depth
- Letters are cards with a 14px radius, using the layered shadow ring (`--shadow-card`). In dark mode they get a single white ring.
- Floating elements (the jump pill, toast and sheets) use `--shadow-float`.
- Sheets are bottom sheets on phones and centered dialogs from 640px up.

## Motion
- A new letter enters with 260ms of opacity plus an 8px rise, on `cubic-bezier(0.2,0,0,1)`. Existing letters never animate.
- Sheets take 400ms on phones and 300ms with a 0.98 scale on desktop. Pressed controls scale to 0.96.
- With reduced motion turned on, everything becomes an opacity fade.
- An unread letter from the other person keeps a 2px ink ring until it has been on screen for 1.5s.
