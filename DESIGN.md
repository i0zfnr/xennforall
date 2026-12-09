# Design Direction: Xenn for all

Dial: ENERGY 2 / RHYTHM 3 / MOTION 1

## Identity

**Newsprint Workshop** — a print-shop catalog of private client-side file tools. Ink on warm paper, ruled lines, hard-edged shadows, one deliberate accent (oxidised red) reserved for the drop zone on hover. No soft gradients, no glass, no pill shapes, no decorative dots. The personality is a drafting desk / letterpress workshop: functional, tangible, numbered like a catalog.

## Color System

**Light**
- Background / page: `#F7F3E8` (warm newsprint)
- Surface / cards: `#FFFDF6`
- Subtle fill: `#EFE9D6`
- Input: `#FFFFFF`
- Border subtle: `#D8CEBB`
- Border card: `#C9C0A9`
- Border hover: `#B7A88E`
- Text main: `#14140F` (ink; >14:1 vs page)
- Text secondary: `#424237`
- Text muted: `#6B685A`
- Brand primary (ink): `#1C1C14` — buttons, rules, active states
- Brand primary hover: `#2C2C24`
- Accent (oxidised red, one deliberate accent): `#B23A2B` — drop-zone hover only
- Focus ring: `#B23A2B`
- Pill good text: `#1C1C14`; pill bad text: `#B23A2B`

**Dark**
- Background: `#151410`; Surface: `#1C1B16`; Subtle: `#232119`
- Input: `#1B1914`
- Border subtle: `#3A352A`; Border card: `#454033`; Border hover: `#5C5544`
- Text main: `#F3EFE3`; Text secondary: `#C9C3B2`; Text muted: `#918C7A`
- Brand primary: `#FFFFFF`; Hover: `#EDEBE0`; Primary text: `#14140F`
- Accent: `#C46B55`; Focus ring: `#C46B55`
- Modal backdrop: `rgba(0,0,0,0.75)` solid (no blur)

Neutrals (white, black, grey) do not count toward the 2-3 core + 1 accent cap (R-29). Core = ink + paper + subtle brown-grey; accent = oxidised red.

## Typography

- Headings & brand: **Fraunces** (600, 800; serif, editorial display)
- Body & controls: **Archivo** (400, 500, 600; sans, catalog utility)
- Monospace only for real data values (file sizes), never as decoration (R-06)

## Identity Motifs & Rules

- **Catalog numbering**: tool cards carry running numbers (CSS counter) — reflects an actual catalog index, not decoration.
- **Hard offset shadows**: `4px 4px 0` / `6px 6px 0` on the hero workstation card and tool workspace only; elevation marker, never soft blur everywhere (R-12, one shadow dose).
- **Squared language**: border-radius ≤ 2px everywhere; no pills, no circles except functional state dots.
- **Ruled structure**: 3px ink top rules on architectural cards; ruled ledger metric row; rules separate sections instead of cards-on-cards.
- **No decorative dots**: eyebrow dot removed; status dots mark real states only (local sandbox dot = real state).
- **One accent**: oxidised red appears only on the hero drop-zone hover border.
- **Glass removed**: modal backdrop is solid, no `backdrop-filter` (R-10).

## Layout

- Container `max-width: 1640px`, gutters `clamp(20px, 3.5vw, 56px)` (R-03, R-05).
- Hero: editorial two columns, copy column constrained, metric row as ruled ledger cells.
- Tool directory: fluid `auto-fill` grid; square cards with border, no floating shadows on hover (border color shift only).
- Architecture: 2-column ruled ledger rows with numbers (R-14 variation via content hierarchy, not identical cards).
- Footer: single rule, no 4-column template (R-05).

## Reason Log (R-31)

- Ink + paper palette: matches "client-side drafting desk" identity and keeps contrast >14:1 light / >15:1 dark (R-25).
- Oxidised red only on drop-zone hover: single accent at the key interaction moment (Part 3).
- Catalog numbers on tools: the product is literally a catalog of tools; numbering is content, not ornament (R-31).
- Squared radius ≤ 2px: print-shop/ledger voice; every element pill-shaped was the AI default being removed (R-11).
- Hard offset shadows only on workstation + workspace: the two surfaces that genuinely lift above the page (R-12).
- Solid modal backdrop: blur on modal + cards + sidebar simultaneously is the excessive-glass tell (R-10).
- Dark mode kept as a working toggle: both themes fully specified (R-34).
