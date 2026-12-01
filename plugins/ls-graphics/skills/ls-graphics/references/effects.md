# Effects

When: the person wants a look on a render: softer, moodier, retro, ready for a social post, a reflection on the screen.

Static mockups and Studio scenes have different effect sets, set in different places:

- **Static** (render_mockup, render_series, render_batch): `effects` with `blur` (`amount`, `focus: {x, y, size}`), `grain`,
  `vignette` and `aberration` (each 0 to 100), and `look` ("warm", "cool", "film", "punchy", "muted", "mono"). No CRT, no reflection dial.
- **Studio** (render_scene): `overrides.effects`, each `{amount}` 0 to 100: `blur` (with `focusX`, `focusY`, `focusSize`), `lensBlur`,
  `vignette`, `grain`, `crt`, `bloom`, `aberration`, `fisheye`, `glassGhosting`, plus `colorBalance` and `grade`. A Studio render comes out
  without the scene's own blur and CRT unless you pass them. The reflection on the glass is not an effect: it is
  `overrides.screen.reflection` (0 to 100). Overrides on a device animation render on the server, not as the live preview: say so.

Recipes (start here and look at the preview):

- Clean product shot: no effects, or a light vignette (Static `effects: {vignette: 15}`, Studio `overrides: {effects: {vignette: {amount: 15}}}`).
- Soft depth: blur with a focus point on the product. Static `effects: {blur: {amount: 60, focus: {x: 0.5, y: 0.5, size: 0.6}}}` (the Static
  blur falls off gently, so it needs a high amount); Studio `overrides: {effects: {blur: {amount: 35, focusX: 0.5, focusY: 0.5}}}`.
- Retro screen: Studio only, `overrides: {effects: {crt: {amount: 40}, grain: {amount: 15}}}` (CRT 30 to 50, grain 10 to 20). On a Static
  mockup the nearest is `look: "film"` with `effects: {grain: 15}`.
- Social post: Static `look: "punchy"` with light grain, `effects: {grain: 8}`; in Studio
  `overrides: {effects: {grade: {contrast: 15, saturation: 10}, grain: {amount: 8}}}`.
- Reflection on the glass: Studio `overrides: {screen: {reflection: 30}}` (20 to 40 reads as glass without hiding the screen).

Change one thing at a time and leave out what the person did not ask about.
