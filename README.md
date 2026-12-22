# Gildi for Claude, Cursor and Gemini CLI

Gildi is a free Discord bot. This plugin connects your AI assistant to Gildi's hosted MCP server, so you can ask it to set up your Discord server. The assistant reads how your server is set up and saves a **draft** of the changes. Nothing changes until you open the draft in Gildi's dashboard and click **Apply**.

## What you need

- Gildi added to your Discord server.
- The **Manage Server** permission in that server.

## Sign in

### Claude

1. Choose **Connect** on Gildi in Claude.
2. Log in with Discord when the Gildi page opens, tick the servers Claude may see, and click **Allow**.

### Cursor

1. Add this to `~/.cursor/mcp.json`, then restart the app:

   ```json
   { "mcpServers": { "gildi": { "url": "https://gildi.gg/mcp" } } }
   ```

2. Log in with Discord when the Gildi page opens, tick your servers and click **Allow**.

### Gemini CLI

1. Run `gemini extensions install https://github.com/Gildi-App/gildi-plugin`.
2. Start Gemini CLI and run `/mcp auth gildi`.
3. Log in with Discord when the Gildi page opens, tick your servers and click **Allow**.

The [setup guide](https://gildi.gg/docs/mcp-server) has the steps for other apps.

## Example requests

- "Set up my new server for a gaming community: rules, announcements, voice channels and a mod team."
- "Add a reward at level 10 that gives the Regular role."
- "Make a private staff category that only Mods can see."
- "Welcome new members in #welcome and give them the Member role."
- "Rename my categories to match, and move the old event channels to Archive."
- "Block scam links with Discord's AutoMod and alert the mods in #mod-log."
- "Start a giveaway for Nitro in #events on Friday at 18:00."
- "Why did my welcome flow stop working?"
- "Which Gildi features are switched on in my server?"

Your assistant gives you a link to the draft. Open it to see each change the way Discord will show it, then click **Apply**.

## What it can see and do

It can see your server's name and plan, its channels and roles, and every Gildi feature with its settings, including your custom flows, saved messages, shop, trivia questions, giveaways and Discord's AutoMod rules. It also sees problems in your setup and why a flow failed, but not who it ran for. It does not see your member list, your moderation cases or your bot's login details. The [privacy policy](https://gildi.gg/privacy) has the full list of what is read.

It can read messages in your channels only if you switch that on for it. It's off by default. When it reads, it sees who wrote each message, by name and Discord ID.

It can draft:

- New roles, categories and channels, also private or read-only ones
- New names, topics and slowmodes for the channels you have, their order, and moves to another category
- New names and colours for the roles you have
- Feature settings, Discord's AutoMod rules, and new or changed flows and saved messages
- Shop items, trivia questions and giveaways

It can't apply anything itself. It can't delete the channels and roles you already have, or change their permissions. A role it drafts never gets Administrator, Manage Server, Manage Roles or Manage Channels.

## Plans

Connecting and drafting are free on every plan. Applying a draft needs Gildi **Plus** or **Pro**. On Free you can still read every draft, and it stays for 7 days.

## Links

- [How it works](https://gildi.gg/features/ai-server-setup)
- [Setup guide](https://gildi.gg/docs/mcp-server)
- [Privacy policy](https://gildi.gg/privacy)
- [Terms](https://gildi.gg/terms)
- [Help](https://gildi.gg/docs/troubleshooting)

Made by [Kyzo Studios](https://kyzostudios.com). MIT licensed.
