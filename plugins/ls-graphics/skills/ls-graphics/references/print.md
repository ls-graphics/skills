# Print identity: cards, letterheads, flyers, envelopes, stationery sets

When: the design is a business card, a letterhead, an envelope, a flyer or any paper, alone or in a stack. This is for a finished
layout; a logo alone is not one: send it as a logo and let the server place it, with no canvas drawn around it.

## Make each file at the placeholder's proportion, not the paper's

The scenes' placeholders are right as they are, and a slot is not always exactly A4, Letter or 3.5 x 2 in: a US card is often 3:2,
a flyer 5:8, a poster 11:17. A file made at the paper size is cut to the slot (a 3.5 x 2 card loses 14% in a 3:2 one).

1. Pick the variant for the person's paper: US for US clients, EU for the others; ask when it is not obvious. The variant picks
   the sheet drawn in the scene.
2. Pick the scenes, then call get_mockup on each, and only then make the files. Each print placeholder's line says what to
   prepare ("prepare at 2048×1365 px (or any 3:2)") and, where the usual paper differs, what a file at that paper loses there
   ("Not 3.5×2: a 3.5×2 card (1.75) loses 14% off the left and right here").
3. Keep one master design per item. For each placeholder make a version at its `aspect_ratio` (get_mockup gives the px size):
   extend the background colour or the margins to the new shape; keep the logo, stripe and text inside a safe area, at least 5%
   of the short side from every edge. Never stretch or squash it.
4. One master in several scenes: one file per distinct proportion, not one file for all.
5. A file you cannot recut (a client's finished file): `fit` "contain" with `fill` set to its edge colour, so the extra space
   reads as more paper. With no `fit` passed the server does this itself when cover would crop more than 8%, and says so;
   `fit` "cover" fills and crops instead.
6. Before reporting, read the checks: a `content_cropped` "Check:" on a print item is a crop to fix first (recut, or contain).
   On the preview, check all four edges of every sheet: no letter, logo or line touches or crosses one.

Paper ratios, to read get_mockup's notes by (a portrait sheet is the same ratio turned, e.g. 4:7):

| Paper | Ratio |
|---|---|
| US Letter, 8.5 x 11 in / Tabloid, 11 x 17 in | 0.77 / 0.65 |
| A4 (and A5, A3), 210 x 297 mm | 0.71 |
| US business card, 3.5 x 2 in | 1.75 |
| EU business card, 85 x 55 mm | 1.55 |
| Envelope US #10, 9.5 x 4.125 in / DL, 220 x 110 mm | 2.3 / 2.0 |

## A stack is the card's colour, not white

The edges of a stack of cards (or any stacked paper) take the card's background colour (the back's, when the back is a solid
colour), so the stack reads as that card printed many times.

- In get_mockup, find what paints the stack's edges: a labelled part or a colour layer whose name says stack, edge, side or
  thickness (often under Details). When the names don't say, call get_mockup with `show_color_layers: true` and pick it on the map.
  Paint it: `layer_colors: [{layer: "<its label, name or id>", color: "#0E3B2E"}]`. A part listed as hidden changes nothing.
- A fanned stack where every card is its own placeholder: put the design (or the card's back) in each, or `contents[].color` with the
  card's colour for the cards under the top one.
- Nothing paints the edges: they stay as the photo has them. Say so; do not claim they match.
- Look at the edges on the preview before reporting.
