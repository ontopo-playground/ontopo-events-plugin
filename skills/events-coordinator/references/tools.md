# Ontopo Events tools

## Places

An event id is enough for every tool that works on an event. Lists cover every place you may work in; narrow them with `place_id` or `account_id`. An Ontopo operator reaches every account and has to narrow them.

| Tool | Use it to |
| --- | --- |
| `list_places` | See where you can work: accounts, your role in each, `can_change_settings`, and places with their ids, what waits there, how many `new_leads` nobody handles and what each is like (about, occasions, guest range, price for each guest). `search` finds one by name. |
| `find_fit` | Match a request to the places of one account: which place, space and event type fit. Every input is optional: `guests`, `date`, `start_time`, `end_time`, `budget` + `budget_per_person`, `occasion`, `features`, `standing`. With `event_id` the request is taken from the event. Returns places best first, each with `fits`, `problems`, `notes`, `about`, `best_space_id`, `best_event_type_id`, spaces (`free`, `held_by`, `hire`) and event types (`estimate`, `per_person`, `within_budget`). `not_checked` says what the request left open. |

## Read

| Tool | Use it to |
| --- | --- |
| `list_events` | See the inbox: every active event in all your places (not lost, not closed and paid), with its place, stage, value, unread count, last message and next step. Filters: `scope` (NEW: without a coordinator, MINE, ALL), `flag`, `stage`, `only_your_turn`, `coordinator_id`, `search`, `place_id`, `account_id`. A page at a time: pass `next_cursor` back as `cursor`. |
| `get_event` | Read one event in full: details with `missing_details`, `occasion`, `requests`, `features` and `budget` (`per_person`, `for_the_whole_event`, `over_budget_by`), the order with ids, totals, payments, offer state, `suggestions`, `can_send_free_text`, `quick_actions`, `flag`, `source`, `follow_up`, `lost` (the reason), `can_take`, `team_notes` (how many comments and calls), and `room`: how many photos and videos, the layout's `layout_id` and `layout_max_guests`, its `floor_plan` (`tables`, `seats`, `shown_to_customer`), or `layout_not_found` when the space has no layout by that name. |
| `get_calendar` | See active events between two dates in all your places, and space conflicts. Narrow with `place_id` to check one place's spaces. |
| `get_insights` | Read the numbers, one block for each place: pipeline, collected, outstanding, by space, type and month, and `lost_reasons`. |
| `get_setup` | Read the setup of one place, by `event_id` or `place_id`: profile, `first_message_link` (the public page where a new customer writes in), policy (deposit %, hold time, VAT), spaces (capacity, features, description, joined spaces, the names of their layouts, room size, setup and cleanup time, own days and hours), catalog (`suggest_for`), event types (occasions, guest range, sections with `suggested` lines), section library, templates, the coordinators an event can be given to, and `can_change_settings`. |
| `get_space` | Read one space in full, by `space_id`: what `get_setup` shows for it, plus its photos and videos, its layouts (style, `max_guests`, photos, `floor_plan` with the room's size, tables and seats) and the events coming up in it. `with_plan_items` adds every item of each plan with its position. |
| `list_customers` | Find a customer id and their history. A customer belongs to the account and is known in every place of it; each event in the history names its place. `search` by name, company, phone or email. |
| `get_customer` | Read one customer in full, by `customer_id`: `numbers` (events, confirmed value, paid, left to pay, open value, next and last event), `pending` with whose turn it is, active events and the latest activity. |
| `list_messages` | Read the conversation; `mark_read` clears unread. |

## Leads and team

All of this is internal. The customer never sees a flag, a follow-up, a source, a call or a comment.

| Tool | Notes |
| --- | --- |
| `take_event` | Takes an event nobody handles for the person you work for. Refused when someone else has it. |
| `set_flag` | `flag` URGENT, PROMISING or DOUBTFUL with an optional `note`; `null` takes it off. |
| `set_follow_up` | `date`, `time` (10:00 unless given) and `note`, or `clear`. One for each event. Becomes the next step when it arrives. |
| `log_call` | A call that took place: `result` (ANSWERED, NO_ANSWER, LEFT_MESSAGE, CALL_BACK), `note`, `date` + `time` when it was not just now, and `follow_up_date`, `follow_up_time`, `follow_up_note`. |
| `list_team_notes` | Comments and calls of an event, and `people`: who can be mentioned. |
| `add_comment` / `remove_comment` | A comment to the team; "@" and a name from `people` sends that person a notice (`mentioned` says who). Only its writer can remove one. |
| `my_work` | The events and follow-ups of the person you work for, by date: LATE, TODAY, TOMORROW, WEEK, LATER, NO_DATE. |
| `list_notices` / `mark_notices_read` | What the app told them, and marking one or all as read. |

## Events

| Tool | Notes |
| --- | --- |
| `create_event` | Creates a Lead in `place_id` (needed when you work in more than one place). Only `title` and `customer` are required: `date`, `start_time`, `end_time` and `guests` may wait. `customer` is an existing id or `{ name, kind: COMPANY\|PRIVATE, phone, company?, language? }`; a known phone reuses that customer. `event_type_id` starts the order from that type; `space_id` adds room hire; `occasion`, `requests`, `features`, `budget` + `budget_per_person` record the request; `source` (WHATSAPP, PHONE, WEBSITE, WALK_IN, REFERRAL, AGENT) says where it came from; `first_message` opens the 24-hour window. |
| `update_event_details` | Title, date, times, guests, space (`space_id`, or `clear_space`), `layout` (the name of one of the space's layouts), occasion (`null` clears), requests, features, budget (0 clears) + `budget_per_person`, source, language. Fills in a lead's missing details. Guests change per-person lines. Not on Closed. |
| `move_event` | Move a Lead to another place of the same account. Its space, event type and room-hire line are taken off; other lines stay as written. |
| `assign_event` | Give an event to a coordinator (`coordinator_id` from `get_setup`); leave it out to give it to nobody. |
| `mark_event_lost` | Any stage except Closed. `reason` (DATE_TAKEN, PRICE, SIZE, NO_ANSWER, OTHER_PLACE, OTHER) and an optional `note`. |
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
| `add_suggestion` | Add a catalog item from `suggestions` in `get_event`. It goes into the section it belongs in, or a new Extras section. |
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
| `send_offer` | Lead or Offer, total above zero, day, hours and guests known. Holds the space; optional `text` above the link. |
| `extend_hold` | Offer only; 24 hours unless `hours` is given. |

## Customers

| Tool | Notes |
| --- | --- |
| `create_customer` | Add a customer to an account without an event: `name`, `kind`, `phone`, and `company`, `email`, `language`. Give `place_id` or `account_id` when you work in several accounts. A known phone is refused. |
| `update_customer` | Change name, company, kind, phone, email or language. An empty company or email removes it. |

## Settings

For an owner's agent with "May change settings" switched on (`can_change_settings`). Otherwise they answer `error.agent_setup_off`. A `save_…` tool adds when given `place_id` and changes when given the record's id: then only what is passed changes, `null` removes a number and an empty list removes a list. `save_layout` always takes the `space_id`, and the `layout_id` to change one. Texts take both languages (`name_en`, `name_he`).

| Tool | Notes |
| --- | --- |
| `update_place` | Name; profile: `about_en`/`about_he`, `occasions`, `min_guests`, `max_guests`, `price_per_person_from`/`to`, `event_days` (0 = Sunday), `opens_at`, `closes_at`; policy: `deposit_percent`, `offer_holds_space_hours`, `free_cancel_hours_before_start`, `prices_include_vat`. |
| `add_place` | Add a place to an account (`account_id`, `name`), empty or copied from `copy_setup_from_place_id`. |
| `save_space` / `remove_space` | `capacity`, `standing_capacity`, `min_guests`, `min_spend`, `description_en`/`he`, `features`, `includes_space_ids` (a joined space), `price`, `unit` (FIXED or PER_HOUR), `active`; the room's size (`width_m` + `length_m`), `setup_minutes`, `cleanup_minutes`, `min_spend_by_weekday` (`[{ weekday, min_spend }]`), its own `days` and `opens_at` + `closes_at`, `team_note`. `layouts` (`[{ en, he }]`) is the whole list of names: a layout left out is removed with its plan and photos, so use `save_layout` for one layout. |
| `save_layout` / `remove_layout` | A layout of a space: `space_id`, and `layout_id` to change one. Name, `style` (ROUNDS, LONG_TABLES, BOARDROOM, U_SHAPE, THEATRE, CLASSROOM, COCKTAIL, CUSTOM), `max_guests`, description, `show_plan_to_customer`. The floor plan: `arrange_for_guests` (not for CUSTOM) or `items`, never both; each replaces the whole plan. `room_width_m` + `room_length_m` set the room. `partly_outside_the_room` in the answer counts what does not fit. |
| `add_space_media` / `remove_space_media` | A photo or video of a space, or of one layout with `layout_id`: `url` (public `https`), `kind` (IMAGE or VIDEO), `caption_en`/`he`, `cover` to put it first. Up to 24 in a gallery. Remove by `media_id` from `get_space`. |
| `save_catalog_item` / `remove_catalog_item` | `category`, name, description, `unit`, `price`, `dishes` (`[{ en, he }]`), `suggest_for` (occasions), `active`. |
| `save_event_type` / `remove_event_type` | Name, `occasions`, `min_guests`, `max_guests`, `active`, and `sections` (the whole list, in order): each with `key`, name, `kind`, `default_unit`, `shown_to_customer`, `customer_can_choose`, `counts_in_total`, `room_hire`, `default_lines` (`catalog_item_id`, `per_guest`, `option_of_choice_en`/`he`, `suggested`) and `default_agenda` (`time`, `title_en`/`he`). A key of the section library or of a stored section starts from it. Leave `sections` out to keep them. |

**Plan items** (`items` in `save_layout`): `kind` (ROUND, RECT, HIGH_TOP, CHAIR, CHAIR_ROW, SOFA, STAGE, DANCE_FLOOR, BAR, BUFFET, SCREEN, DJ, DOOR, PILLAR, PLANT, TEXT), `x` and `y` (the middle, in centimetres from the room's top-left corner), and optionally `w`, `h`, `r` (degrees clockwise), `seats`, `seating` (RECT only: AROUND, SIDES, ONE_SIDE) and `label`.

The team and Ontopo operators are managed in the app only.

## Local playground only

`customer_send_message`, `customer_choose_option`, `customer_accept_offer`, `customer_pay`, `customer_answer_change`, `customer_save_meal_choices` act as the customer. The hosted server does not offer them.
