# Hero product shot

When: a landing page needs the product shown on a device or in a scene, in one look or in several.

1. Reading line: the product, the page's crop (wide hero, square card), the screen image, brand yes or no.
2. Use the `hero-variants` prompt if the host offers it.
3. Search two or three mockups that fit the product and the crop; show the person the numbered results and let them pick when it is not obvious.
4. Render the pick first. Look at the preview, then offer variants, one change each: other devices or other variants of the
   mockup in one render_batch; product colours in one preview_colorways sheet; backgrounds in one render_batch table (a
   background per row); a look as separate render_mockup calls, which run in parallel.
5. For a hero that moves, offer a video of the site on a device (full MCP tier) as a second step, not the first: capture_video, then render_scene with device.
