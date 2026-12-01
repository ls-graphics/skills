# ls.graphics

Put your screenshots, logos and designs into professional product mockups, right from your AI assistant.

This plugin connects Claude (claude.ai, the Claude app, Cowork and Claude Code) and ChatGPT to the ls.graphics MCP server
at `https://mcp.ls.graphics/mcp`, and adds the `ls-graphics` skill, which tells the assistant when to reach for mockups and
how to run a job: read the brief, pick the scene, prepare the images, render, and look at every preview before reporting.

## What you can do

- Find a mockup in the ls.graphics library: phones, laptops, tablets, packaging, apparel, print and more.
- Render it with your own screenshots, logos and colors, as PNG or JPEG.
- Make an animated video of your site or app on a device, or a 3D shot, from a Live or Studio scene.
- Compare several color schemes side by side before the final render.
- Render one design on several mockups, or a set of sizes (App Store, social posts, OG images), in one go.
- Capture a public web page and show it on a device.
- Open any result in the ls.graphics online editor to adjust it by hand.

ls.graphics places your own images into prepared scenes; it does not generate or alter artwork. Renders run on your own
computer when the ls.graphics helper is paired with your account (`npx -y @ls.graphics/connect@latest` sets it up), otherwise
in the ls.graphics cloud.

## Sign-in

Searching the library works right away. The first render asks you to sign in to your ls.graphics account (OAuth); the
connection is a key you can see and revoke at https://www.ls.graphics/profile/api-keys.

## Install

- Claude Code: `/plugin marketplace add ls-graphics/skills`, then `/plugin install ls-graphics@ls-graphics`.
- claude.ai and the Claude app: Customize → Plugins → Add → Add marketplace (`ls-graphics/skills`), or Upload plugin (a ZIP of
  this folder); then open the plugin's Connectors tab and press Connect.
- The skill alone, for any agent that reads skills: `npx skills add ls-graphics/skills`.
- Any other MCP client: add the server URL `https://mcp.ls.graphics/mcp`, or run `npx -y @ls.graphics/connect@latest`.

## Example prompts

- "Put this app screenshot into an iPhone mockup on a dark background."
- "Show a coffee cup mockup in three color schemes from our brand colors, then render the one I pick."
- "Make a press kit from this logo: a business card, a tote bag and a poster."
- "Render these five screens as App Store screenshots at 1290 x 2796."

## Links

Website https://www.ls.graphics · Guides https://www.ls.graphics/guides · Support https://www.ls.graphics/contact ·
Privacy https://www.ls.graphics/privacy-policy · Terms https://www.ls.graphics/terms-of-service

MIT, see `LICENSE`. The ls.graphics service, mockups and renders follow the [Terms of Service](https://www.ls.graphics/terms-of-service).
