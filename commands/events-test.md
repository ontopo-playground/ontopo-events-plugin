---
description: Walk through every Ontopo Events tool as a venue coordinator and report what worked and what didn't
---

Test the Ontopo Events MCP server from this plugin. It is a playground with example data: WhatsApp messages and payments are stood in, nothing reaches a real customer and no card is charged, so every tool may be used freely. Do not change any code.

Work through the tools as a venue coordinator would:

1. Places: `list_places` (does each place say what it is like?). If there is more than one, compare `list_events` with and without `place_id`, and try `create_event` and `get_setup` without a place: the error should say which places to choose from.
2. Read: `list_events` (also with a small `limit`, following `next_cursor` to the end), `get_event` on two events, in different places if you can, `get_calendar`, `get_insights`, `get_setup` by event, `list_customers`, `get_customer` on one with several events (do `pending` and `left_to_pay` agree with `get_event`?), and `get_space` on the space of one event (does `room` in `get_event` agree with it?).
3. Intake: take a request in words, for example "a company evening for 30 people, up to ₪200 a person, we need a screen", and run `find_fit` with what it says. Say which place and space you would offer and why, from the answer and the `about` texts. Run it again with something that cannot fit (far too many guests) and see whether the problems explain it.
4. Customers: `create_customer`, the same phone again (it should be refused), `update_customer`.
5. A lead with missing details: `create_event` with only a title, the customer, an occasion and a budget for each guest. Check `missing_details`, try `send_offer` (it should be refused and say what to do), `send_template` `ask_details`, then fill the details with `update_event_details`, choosing a space from `find_fit` with the `event_id`. If the account has another place, `move_event` a lead there and back.
6. Build the order: `add_section`, `add_line`, `update_line`, `add_agenda_item`, `add_note`, and `add_suggestion` for one of the `suggestions` in `get_event`. Check `budget` and `over_budget_by`. Set the event's `layout` to one of its space's layouts with `update_event_details` and check `room`: the plan's tables and seats, and `layout_max_guests` against the guests. A layout name the space does not have should be refused, with the names it does have. Give the event to a coordinator with `assign_event`.
7. Talk to the customer: `list_messages`, `send_message`, `send_template`, `send_offer`, `extend_hold`.
8. Money and closing: `record_payment`, `mark_event_lost`, `reopen_event`, `close_event`.
9. Settings: check `can_change_settings` in `get_setup`. If it is false, call `update_place` once and see whether the error tells you what to ask the user, then stop there. If it is true: `add_place` named "Test place", describe it with `update_place`, add two spaces and a joined space with `save_space` (give one a room size, `setup_minutes` and its own `days`), a layout with `save_layout` (`style` ROUNDS, `arrange_for_guests` 20: two tables and 20 seats), the same layout with `show_plan_to_customer` false (the plan stays, `shown_to_customer` is false), far too many guests for the room (`partly_outside_the_room` should say so), a photo with `add_space_media` from a public `https` image address, and read it all back with `get_space` and `with_plan_items`. Then an item with `save_catalog_item` (`suggest_for` an occasion), an event type with `save_event_type` (one section with a suggested line), run `find_fit` and see the new place in it, then clean up with the `remove_…` tools, the photo (`remove_space_media`) and the layout (`remove_layout`) before their space. A place cannot be removed by a tool: say that it is left behind.
10. Try a few wrong inputs (a missing event id, a past date, a negative amount, a space id of another place, `save_layout` with both `arrange_for_guests` and `items`, an `http` photo address) and see whether the error says what to fix.

If the server's tools are not available, stop and say how to connect it (see the plugin's README) instead of guessing.

Report at the end: what worked, and for every problem the tool, what you sent, what came back and what you expected. Say also where a tool's description or answer was unclear to you as an agent.

$ARGUMENTS
