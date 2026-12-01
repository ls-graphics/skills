# App Store and Google Play series

When: the person has several app screens and wants store screenshots or a slide set.

1. Reading line: device, store sizes, the screens in order, brand yes or no.
2. Use the `screen-series` prompt if the host offers it. It gives the order and the caption rules.
3. Pick one device mockup and use the same one for the whole set, so the series looks like one product. Static scenes are all 4:3 landscape: the store size is cropped from it (composition), never searched for as a vertical scene.
4. Render the first screen alone and look at it. Then one render_series per store size renders all the screens, in order, with that size as its composition (App Store 1290×2796, Google Play 1080×1920): render_series takes one size, not a list. Each file counts as one render: for a long set, dry_run first and check get_account's limit.
5. Look at every preview of the set side by side: same device, same background, screens in the order the person gave.
6. Report with each series' ZIP link. State the sizes that were rendered.

Ask only: which store (App Store, Google Play or both) and whether there are captions. Put captions into the screenshots first;
the server draws no text overlays.
