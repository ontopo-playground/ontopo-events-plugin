---
description: Walk through every Ontopo Events tool as a venue coordinator and report what worked and what didn't
---

Test the Ontopo Events MCP server from this plugin. It is a playground with example data: WhatsApp messages and payments are stood in, nothing reaches a real customer and no card is charged, so every tool may be used freely. Do not change any code.

Work through the tools as a venue coordinator would:

1. Places: `list_places`, then `switch_place` to another place and back (if the account has more than one).
2. Read: `list_events`, `get_event` on two events, `get_calendar`, `get_insights`, `get_setup`, `list_customers`.
3. Create an event with `create_event`, give it to a coordinator with `assign_event`, then build its order: `add_section`, `add_line`, `update_line`, `add_agenda_item`, `add_note`.
4. Talk to the customer: `list_messages`, `send_message`, `send_template`, `send_offer`, `extend_hold`.
5. Money and closing: `record_payment`, `mark_event_lost`, `reopen_event`, `close_event`.
6. Try a few wrong inputs (a missing event id, a past date, a negative amount) and see whether the error says what to fix.

If the server's tools are not available, stop and say how to connect it (see the plugin's README) instead of guessing.

Report at the end: what worked, and for every problem the tool, what you sent, what came back and what you expected. Say also where a tool's description or answer was unclear to you as an agent.

$ARGUMENTS
