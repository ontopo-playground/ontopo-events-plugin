# Ontopo Events tools

## Places

An event id is enough for every tool that works on an event. Lists cover every place you may work in; narrow them with `place_id` or `account_id`. An Ontopo operator reaches every account and has to narrow them.

| Tool | Use it to |
| --- | --- |
| `list_places` | See where you can work: accounts, your role in each, places with their ids and what waits there. `search` finds one by name. |

## Read

| Tool | Use it to |
| --- | --- |
| `list_events` | See the inbox: every active event in all your places (not lost, not closed and paid), with its place, stage, value, unread count, last message and next step. Filters: `stage`, `only_your_turn`, `coordinator_id`, `search`, `place_id`, `account_id`. A page at a time: pass `next_cursor` back as `cursor`. |
| `get_event` | Read one event in full: order with ids, totals, payments, offer state, `can_send_free_text`, `quick_actions`. |
| `get_calendar` | See active events between two dates in all your places, and space conflicts. Narrow with `place_id` to check one place's spaces. |
| `get_insights` | Read the numbers, one block for each place: pipeline, collected, outstanding, by space, type and month. |
| `get_setup` | Read the setup of one place, by `event_id` or `place_id`: policy (deposit %, hold time, VAT), spaces, catalog, event types, section library, templates, and the coordinators an event can be given to. |
| `list_customers` | Find a customer id and their history, in all your places. A customer belongs to one place. |
| `list_messages` | Read the conversation; `mark_read` clears unread. |

## Events

| Tool | Notes |
| --- | --- |
| `create_event` | Creates a Lead in `place_id` (needed when you work in more than one place). `customer` is an existing id or `{ name, kind: COMPANY\|PRIVATE, phone, company?, language? }`. `event_type_id` starts the order from that type; `space_id` adds room hire; `first_message` opens the 24-hour window. |
| `assign_event` | Give an event to a coordinator (`coordinator_id` from `get_setup`); leave it out to give it to nobody. |
| `update_event_details` | Title, date, times, guests, space, layout, budget, language. Guests change per-person lines. Not on Closed. |
| `mark_event_lost` | Any stage except Closed. |
| `reopen_event` | Lost → Lead; the earlier offer is cleared. |
| `close_event` | Confirmed only, on its date or later. |
| `record_payment` | Marks the payment that is due as paid; `method` = transfer (default), cash, cheque. No amount. |

## Order

Section kinds: `ITEMS` (priced lines), `AGENDA` (times), `TERMS` (payment and terms, stays last), `NOTES` (team only).

| Tool | Notes |
| --- | --- |
| `add_section` | `template_key` from the section library, or `name` + `kind`. |
| `update_section` / `remove_section` | Remove deletes everything inside and cannot be undone. |
| `add_line` | ITEMS only. `catalog_item_id`, or custom `name`, `unit`, `quantity`, `unit_price` (₪). |
| `update_line` / `remove_line` | Give only what changes. |
| `set_line_done` | Event-day checklist; Confirmed only. |
| `make_choice` / `select_option` | Turn lines into a choice; record the customer's pick. |
| `add_agenda_item` / `update_agenda_item` / `remove_agenda_item` | AGENDA only, e.g. 13:00 Lunch. |
| `add_note` | Internal note on a section, any stage. |

## Conversation

| Tool | Notes |
| --- | --- |
| `send_message` | Free text, only inside the 24-hour window. |
| `send_template` | Any time. Keys: `ask_details`, `offer`, `offer_reminder`, `lunch_reminder`, `payment_link`, `event_update`, `thank_you`. |
| `send_offer` | Lead or Offer, total above zero. Holds the space; optional `text` above the link. |
| `extend_hold` | Offer only; 24 hours unless `hours` is given. |

## Local playground only

`customer_send_message`, `customer_choose_option`, `customer_accept_offer`, `customer_pay`, `customer_answer_change`, `customer_save_meal_choices` act as the customer. The hosted server does not offer them.
