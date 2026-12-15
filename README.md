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

## Children's data

Sports clubs use Teamix for youth teams, so a club's records include children: name, team, date of birth if a parent adds it, event replies, attendance, absences, club dues and member document status. Club staff (coaches and admins) enter and manage these records. Parents and guardians link to their children and act for them.

- **What Claude sees:** only what the signed-in user can already see in Teamix. A parent sees their own children; a coach or admin sees the members of the teams and club they manage. Nothing else is exposed.
- **What Claude can change:** only what the user's Teamix role allows, and only the kinds of change the user ticks on the sign-in screen. Examples: a parent replies to an event or reports an absence for their own child; a coach marks attendance.
- **Who is responsible:** when staff enter a child's data, the club must have the permission of the child's parent or guardian and inform them. Accounts require a minimum age of 15; younger users need a parent's or guardian's consent.
- **How it's used:** Teamix uses this data only to run the club's teams. It does not use MCP traffic to train AI models and does not store the contents of the user's chat with Claude.
- **Rights:** parents and guardians can ask info@teamix.cz at any time for access to or deletion of their child's data.
- **Full notice:** https://getteamix.com/privacy (sections 8, "Using Teamix from AI clients", and 9, "Children").
