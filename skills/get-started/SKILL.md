---
name: get-started
description: Use Teamix, the sports club app, through its MCP tools - see upcoming trainings and matches, reply for yourself or your child, report absences, manage events as a coach and read or post in team chats.
---

# Get started with Teamix

Teamix is a sports club app. Clubs contain teams. Events are trainings, matches, tournaments and other club events. After OAuth you act as the signed-in user, with exactly their permissions in Teamix: a player sees their own events, a parent sees their children's, a coach can manage their team.

## First call

Call `get_my_context` once at the start. It returns the user's time zone, the current date and time, their clubs and teams with ids and roles, and the children they are a guardian of. Resolve names like "U12", "the girls' team" or "Thursday" from it yourself. Never ask the user for ids.

## Times

Send event times as local times in the user's time zone, for example `2026-11-19T18:30`. Show the user `startLocal` / `endLocal`, not raw UTC.

## Core workflows

### What's on

Use `list_events` (upcoming by default, or pass `from` / `to`) and `get_event` for details, location and who is coming. When an event has a `url`, offer it so the user can open it in Teamix.

### Reply to an event

When the user says they can or can't make an event, call `respond_to_event` (`going`, `not_going` or `undecided`). No confirmation is needed for their own reply. For a child ("Tom can't come Saturday"), pass the child's id from `get_my_context` as `childId`.

### Absences

"I'm away 3-10 March" means `create_absence` with plain dates. Leave out `teamIds` to cover all teams. Use `list_absences`, `update_absence` and `delete_absence` to manage them.

### Coach tasks

`create_event`, `update_event` and `cancel_event` change what the whole team sees. Say exactly what will change and wait for a yes first. Cancelling notifies everyone invited. Ask first as well before `nudge_undecided`, `set_member_attendance`, `uncancel_event` and the event guest tools. Use `get_team_attendance` for attendance stats.

### Chats and board

`list_chats`, then `read_chat` with its id. Before `send_chat_message`, `create_board_post` or `reply_to_board_post`, show the exact text and wait for a yes. The message appears under the user's name.

### Personal

`get_my_attendance`, `list_my_dues`, `list_my_documents`, `list_notifications` and `vote_in_poll` cover the user's own data.

## Errors and boundaries

- `FORBIDDEN` means the user's role in Teamix does not allow the action. Say so; do not retry another way.
- `INSUFFICIENT_SCOPE` means the connection lacks that permission (for example it was connected read-only, or without messaging). The user can reconnect Teamix and allow it.
- Teamix does not take payments in the assistant. `list_my_dues` only shows what is owed.
- Never claim access to clubs or teams that `get_my_context` does not list.
