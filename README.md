# GlowTheory for Claude

Connect Claude to your GlowTheory account. Claude can read your skin profile, AM/PM routine and shelf, then check your routine, check a product before you buy it, plan your skin for an event and log how your skin feels.

## Claude Code

```
/plugin marketplace add equationxlabs/glowtheory-agents
/plugin install glowtheory@glowtheory
```

Sign in to GlowTheory in your browser the first time a tool runs.

Or add only the MCP server:

```
claude mcp add --transport http glowtheory https://mcp.glowtheory.app/mcp
```

## Claude, ChatGPT and other apps

Add a custom connector with this URL:

```
https://mcp.glowtheory.app/mcp
```

Full steps for each app: https://glowtheory.app/connect

## Skills

- `routine-check`: conflicts, too many actives, repeated ingredients
- `product-check`: does this product fit your skin and routine
- `event-prep`: a countdown plan for a wedding, shoot or trip
- `skin-checkin`: log how your skin feels and get a plan for tonight

GlowTheory gives educational skincare guidance. It isn't medical advice.
