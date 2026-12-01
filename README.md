# ls.graphics skills

The ls.graphics MCP server and the `ls-graphics` skill for AI agents. Ask your assistant for a mockup and it puts your
own screenshots, logos and designs on phones, laptops, packaging, apparel and print, renders App Store, social and OG
images, compares brand colour schemes and makes animated device videos, all rendered by ls.graphics.

- MCP server: `https://mcp.ls.graphics/mcp`
- Skill: [`plugins/ls-graphics/skills/ls-graphics/SKILL.md`](plugins/ls-graphics/skills/ls-graphics/SKILL.md)
- More: https://ls.graphics/mcp

Searching the library works right away; the first render asks you to sign in to your ls.graphics account (OAuth).

## Install

### Claude Code

```
/plugin marketplace add ls-graphics/skills
/plugin install ls-graphics@ls-graphics
```

From a shell: `claude plugin marketplace add ls-graphics/skills`, then `claude plugin install ls-graphics@ls-graphics`.

### claude.ai and the Claude app

Customize → Plugins → Add marketplace, enter `ls-graphics/skills`, then install **ls.graphics** from the list and press
Connect on the plugin's Connectors tab.

### Other agents (Cursor, Codex, Gemini CLI and more)

Add the skill:

```
npx skills add ls-graphics/skills
```

and connect the MCP server at `https://mcp.ls.graphics/mcp`, or let the installer set up both:

```
curl -fsSL https://ls.graphics/connect.sh | sh
```

## Layout

- `.claude-plugin/marketplace.json`: the marketplace (name `ls-graphics`)
- `plugins/ls-graphics/`: the plugin: MCP server config, the skill and its references

## Licence

MIT, see [LICENSE](LICENSE). It covers the skill and plugin files in this repo, not the ls.graphics service, mockups or renders: those follow the [ls.graphics Terms of Service](https://www.ls.graphics/terms-of-service).
