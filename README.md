# Teamix plugin for Claude

Plugin packaging for [Teamix](https://getteamix.com), the sports club app. It connects Claude to the hosted Teamix MCP server at `https://teamix.cz/api/mcp` and adds a `get-started` skill that explains the core workflow.

This repository holds connector packaging only (manifest, MCP config, skill and assets). The Teamix application itself is proprietary.

Docs: [https://getteamix.com/mcp](https://getteamix.com/mcp)

## What you can do

After you sign in with OAuth, Claude acts as you, with exactly your permissions in Teamix. See upcoming trainings, matches and tournaments, reply for yourself or your child, report absences, check attendance and dues, and read or post in team chats. Coaches can create, update and cancel events and nudge players who haven't replied.

On the sign-in screen you choose what Claude may change. Sending messages stays off unless you tick it.

## Install

Install **Teamix** from the Claude plugin directory, then complete OAuth when Claude asks you to connect.

To add the server by hand in Claude Code:

```bash
claude mcp add --transport http teamix https://teamix.cz/api/mcp
```

## Try it

- "What's on for my team this week?"
- "Tom can't come to Saturday's match."
- "I'm away 3-10 March."
- "How many are coming to Thursday's training?"

## Support

- Docs and help: [https://getteamix.com/mcp](https://getteamix.com/mcp)
- Privacy: [https://getteamix.com/privacy](https://getteamix.com/privacy)
- Terms: [https://getteamix.com/terms](https://getteamix.com/terms)
- Contact: info@teamix.cz
