# Spots Events tools

## Places

An event id is enough for every tool that works on an event. Lists cover every place you may work in; narrow them with `place_id` or `account_id`. A Spots operator reaches every account and has to narrow them.

| Tool | Use it to |
| --- | --- |
| `list_places` | See where you can work: accounts, your role in each, `can_change_settings`, `can_manage_team`, `closed_places` (switched off; `update_place` with `open: true` brings one back), and places with their ids, what waits there, how many `new_leads` nobody handles and what each is like (about, occasions, guest range, price for each guest). `search` finds one by name. |
| `find_fit` | Match a request to the places of one account: which place, space and event type fit. Every input is optional: `guests`, `date`, `start_time`, `end_time`, `budget` + `budget_per_person`, `occasion`, `features`, `standing`. With `event_id` the request is taken from the event. Returns places best first, each with `fits`, `problems`, `notes`, `about`, `best_space_id`, `best_event_type_id`, spaces (`free`, `held_by`, `hire`) and event types (`estimate`, `per_person`, `within_budget`). `not_checked` says what the request left open. `kosher` (KOSHER, MEHADRIN): a kitchen that is not kosher fits only by a one-time permit. |

## Read

| Tool | Use it to |
| --- | --- |
| `list_events` | See the inbox: every active event in all your places (lost ones, and closed ones that are paid, only with `stage` LOST or CLOSED), with its place, stage, value, unread count, last message and next step. Filters: `scope` (NEW: without a coordinator, MINE, ALL), `phase` (INCOMING: nobody handles it or no first contact yet, OPEN, OFFER: an offer or a contract is out, PRODUCTION: confirmed), `flag`, `stage` (not together with `phase`), `only_your_turn`, `coordinator_id`, `search`, `place_id`, `account_id`. A page at a time: pass `next_cursor` back as `cursor`. |
| `get_event` | Read one event in full: details with `missing_details`, `occasion`, `requests`, `features` and `budget` (`per_person`, `for_the_whole_event`, `over_budget_by`), the order with ids, totals, payments, offer state, `offer_checks` (what to look at before the offer goes out; `blocks` stops it), `changed_since_offer` (what the customer has not seen yet), `cancellation` (its `steps`, or `free_until` when it has none), `suggestions`, `can_send_free_text`, `quick_actions`, `goal` (what a lead or an offer is moved toward, and where that stands), `flag`, `source`, `follow_up`, `lost` (the reason), `can_take`, `may_change` (false: someone else's event, to read only), `price_day` and `prices_moved` (the price list says something else now), `team_notes` (how many comments and calls), and `spaces`: the spaces of the event, the first one first, each with its `hire`, how many photos and videos, the layout's `layout_id` and `layout_max_guests`, its `floor_plan` (`tables`, `seats`, `shown_to_customer`), or `layout_not_found` when the space has no layout by that name. |
| `get_calendar` | See active events between two dates in all your places, and space conflicts. Narrow with `place_id` to check one place's spaces. Also `follow_ups`, `hold_ends`, `tasks_due`, `payments_due`, and `free_hours`: what can still be sold in each space. `day_notes` is what the team wrote on the days; `holidays` and `shabbat` are there for places in Israel. `all_places` reads every place of an account in one go. |
| `get_kitchen_plan` | The kitchen's days: portions of each dish by day, and each event with its dishes, diets and allergies. No prices. At most 45 days. |
| `get_production_plan` | Production's days: setup, event and clearing times, layout, staff and tasks, and `too_close` when two events in a space leave too little time. |
| `get_insights` | Read the numbers, one block for each place: pipeline, collected, outstanding, by space, type and month, `lost_reasons`, and `survey` (what customers said after their events). |
| `get_setup` | Read the setup of one place, by `event_id` or `place_id`: profile, `first_message_link` (the public page where a new customer writes in), policy (deposit %, hold time, VAT), `policies` (the named ones and Regular), `contract` where the place signs contracts, `web_page`, spaces (capacity, features, description, joined spaces, the names of their layouts, room size, setup and cleanup time, own days and hours), catalog (`suggest_for`), event types (occasions, guest range, sections with `suggested` lines), section library, templates, the coordinators an event can be given to, the General event (`general_event`), and `can_change_settings`. |
| `get_space` | Read one space in full, by `space_id`: what `get_setup` shows for it, plus its photos and videos, its layouts (style, `max_guests`, photos, `floor_plan` with the room's size, tables and seats) and the events coming up in it. `with_plan_items` adds every item of each plan with its position. |
| `list_customers` | Find a customer id and their history. A customer belongs to the account and is known in every place of it; each event in the history names its place. `search` by name, company, phone or email. |
| `get_customer` | Read one customer in full, by `customer_id`: `numbers` (events, confirmed value, paid, left to pay, open value, next and last event), `pending` with whose turn it is, active events, `past_events` and the latest activity. |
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
| `my_work` | The events and follow-ups of the person you work for, by date: LATE, TODAY, TOMORROW, WEEK, LATER, NO_DATE. `needs_now` says why one needs someone today: WROTE, LATE, BLOCKED, TURN, URGENT. `everyone` (with `place_id`) reads a whole place. |
| `list_notices` / `mark_notices_read` | What the app told them, and marking one or all as read. |
| `set_my_language` | The language the app speaks to the person you work for: `app_language` he or en. |

## Calls, visits and tastings

| Tool | Notes |
| --- | --- |
| `set_meeting` | `kind` VISIT, CALL, TASTING, SKETCH (floor plan), PRODUCTION or OTHER with `times`: one is set, up to 6 are proposed and the customer picks. `minutes`, `team_person_id`, `where`, `note`; `tell_customer` (on by default). Warns when the team member is busy; `even_if_busy` sets it anyway. `meeting_id` changes one. |
| `finish_meeting` | It took place: `result` says what came out of it. `reached: false` when they did not answer or did not come. Do not also log the call. |
| `cancel_meeting` | Cancels it and tells the customer, unless `tell_customer` is false. |
| `get_call_times` | The times a customer can book a call at now, for one event. They choose by themselves through `send_template` `book_call`. |
| `set_visit_needed` | Skips the visit of one lead, or asks for it again. Changes only what the lead is moved toward. |
| `block_my_time` / `unblock_my_time` | A time the person you work for is not free. Listed in `blocked_times` of `my_work`. |

## Dates

| Tool | Notes |
| --- | --- |
| `hold_date` | Holds a date of a Lead or an Offer, or lets it go with `release`. Says who holds it before. |
| `save_date_option` / `remove_date_option` | Another date the customer considers, up to 6, each with its hours and spaces (`more_space_ids`). |
| `prefer_date_option` | Makes one of them the event's own date. |
| `block_days` / `unblock_days` | Closes days of a place or a space. The answer lists events already there. Only when the user asks. |
| `save_day_note` / `remove_day_note` | A note of the team on one day or several (`from`, `to`, hours if needed), for one place or `all_places`. `kind` PRICE is what the day costs in words; it changes no offer. With `note_id` the whole note is replaced. A note for all places needs someone who works in all of them. |
| `show_holiday` | Hides a holiday from the team's calendar, or shows it again. `date` and `key` come from `holidays` in `get_calendar`. |

## Event meet

| Tool | Notes |
| --- | --- |
| `open_event_meet` | One page the team and the customer open together during a call, by the same link. Ask whether prices show (`show_prices`). `send_to_customer` sends the link on WhatsApp. |
| `get_event_meet` | What is on the board now: dates, spaces, layouts, menus with their dishes, what is chosen and who liked what. `with_tables` adds the tables of the chosen layout. |
| `update_event_meet` | Changes the board; both sides see it at once. The event stays as it is. `add_menu_options` puts menus on the board to compare (up to 6), `add_menu_ids` chooses, `remove_menu_ids` takes them off the board. `move_tables` moves tables of the chosen layout. |
| `event_meet_hold` | Holds dates of the board, and writes the dates, guests and space on the event. |
| `event_meet_send_offer` | Puts the whole board on the event and sends it as the offer. The chosen menu goes on it; when several are on the board and none is chosen, all of them go and the customer chooses. Get the user's yes first. |
| `end_event_meet` | Closes the link. What was sent or held stays, the rest is dropped. |

## Events

| Tool | Notes |
| --- | --- |
| `create_event` | Creates a Lead in `place_id` (needed when you work in more than one place). Only `title` and `customer` are required: `date`, `start_time`, `end_time` and `guests` may wait. `customer` is an existing id or `{ name, kind: COMPANY\|PRIVATE, phone, company?, language? }`; a known phone reuses that customer. `event_type_id` starts the order from that type; `space_id` adds room hire; `occasion`, `requests`, `features`, `budget` + `budget_per_person` record the request; `source` (WHATSAPP, PHONE, WEBSITE, WALK_IN, REFERRAL, AGENT) says where it came from; `first_message` opens the 24-hour window; `note` is what was said on a call, kept as a team comment; `flag` marks it. `coordinator_id` says who handles it (the person you work for unless given), or `leave_in_incoming` leaves it for a manager to share out. `contacted` only when the team already talked it over with the customer. `kosher` (KOSHER, MEHADRIN, NOT_KOSHER) when the customer said. |
| `update_event_details` | Title, date, times, guests, space (`space_id`, or `clear_space`) and `layout` (the name of one of its layouts) for the first space, `spaces` to add another space, change the layout or `hire` of one, or take one off (`remove: true`), up to 8 in all, occasion (`null` clears), requests, features, budget (0 clears) + `budget_per_person`, source, language. Fills in a lead's missing details. Guests change per-person lines. Not on Closed. `kosher` (KOSHER, MEHADRIN, NOT_KOSHER; null = not said); the answer's `kosher_check` lists what to solve. |
| `set_event_type` | Another event type for a Lead or an Offer, or `null` for the General event. What the team added or changed stays. |
| `fire` | Confirmed only: the text for the team's WhatsApp group, `run_by` (who runs the event from here) and `done: true` once the team was told. |
| `move_event` | Move a Lead to another place of the same account. Its space, event type and room-hire line are taken off; other lines stay as written. |
| `assign_event` | Give an event to a coordinator (`coordinator_id` from `get_setup`); leave it out to give it to nobody. |
| `mark_event_lost` | Any stage except Closed. `reason` (DATE_TAKEN, PRICE, SIZE, NO_ANSWER, OTHER_PLACE, OTHER) and an optional `note`. |
| `reopen_event` | Lost → Lead; the earlier offer is cleared. |
| `close_event` | Confirmed only, on its date or later. |
| `record_payment` | A payment made outside the app; `method` = transfer (default), cash, cheque. The whole payment that is due next, unless `payment_id` picks another, `amount` says less came, or `paid_on` says it came earlier. |

## Order

Section kinds: `ITEMS` (priced lines), `AGENDA` (times), `TERMS` (payment and terms, stays last), `NOTES` (team only).

| Tool | Notes |
| --- | --- |
| `add_section` | `template_key` from the section library, or `name` + `kind`. `food` is the menu: every place has it, and it goes right after the spaces. |
| `update_section` / `remove_section` | `move` UP or DOWN changes the order of the sections; the spaces and the menu stay first. Remove deletes everything inside and cannot be undone. |
| `add_line` | ITEMS only. `catalog_item_id`, or custom `name`, `unit`, `quantity`, `unit_price` (₪). |
| `add_suggestion` | Add a catalog item from `suggestions` in `get_event`. It goes into the section it belongs in, or a new one: the menu for food, Extras for the rest. |
| `update_line` / `remove_line` | Give only what changes. |
| `set_line_done` | Event-day checklist; Confirmed only. |
| `make_choice` / `select_option` / `remove_choice` | Turn lines into a choice; record the customer's pick; make the options ordinary lines again (each then counts in the total). |
| `add_agenda_item` / `update_agenda_item` / `remove_agenda_item` | AGENDA only, e.g. 13:00 Lunch. |
| `add_note` / `remove_note` | Internal note on a section, any stage. |
| `set_dinner` | The food of an offer (Lead and Offer): the whole list. One meal is set, two or more are the customer's choice; or menus by the course. Never both kinds together. Returns `total_from` and `total_to`. |
| `set_offer_extra` | Drinks, coffee or another extra on an offer: `INCLUDE` (in the price), `CHOICE` (the customer may add it) or `NONE`. |
| `nearby_dishes` | Dishes that confirmed events around the date already serve. For the team only. |
| `suggest_kitchen_dish` | Offers a dish the kitchen makes within two days to a Lead or an Offer of the user's (sales, production, managers): `as` DISH (takes a pick), BONUS (free, on top) or NONE (takes it back). `key` is from `get_kitchen_plan`. |
| `list_kitchen_suggestions` / `answer_kitchen_suggestion` | The dishes suggested for an event, and adding it to the order or passing on it. For the team only. |
| `add_menus` | Puts menus of the place on the order; `as: CHOICE` lets the customer pick between menus of one type, or add one. It joins a menu of the same type already on the order. |
| `set_menu` | One menu of the order: `pick` (all picked dishes, by name or id), and for this event only `options`, `choose`, `over_price`, name, price, quantity. `keep` also saves the list in the settings. |
| `answer_menu_request` | Approves or declines a customer's request to move to a cheaper menu, or go without one, after they approved (`menu_status.requests`). |
| `close_menu` | Closes a confirmed event's menu for the kitchen; `closed: false` opens it. |
| `set_choice_optional` | Whether the customer may leave a choice empty. |
| `set_discount` / `answer_discount` | A percentage or an amount, on a line or the whole order. Above the place's limit it waits for a manager. |
| `set_event_price` | One price for this event only, of a line or with `option_id` of a dish that costs extra. `null` goes back to the price list. Lead or Offer. Below the list only as far as the place's discount limit, except for a manager. |
| `preview_prices` | What the order would cost on another `date` or with another `event_type_id`. Changes nothing. |
| `follow_prices` | Moves the order to the price list after `prices_moved`; `keep: true` leaves its prices. Prices typed on the event always stay. |
| `follow_policy` | Takes the terms of the event's policy as they are now, after `policy_changed`; `keep: true` leaves the event's own. Payments or cancellation terms typed on the event always stay. |
| `set_terms` | Deposit, payment schedule and what canceling costs, for this event. Lead or Offer. |
| `discard_draft` | Back to the last version that was sent. Cannot be undone: ask first. |
| `cancel_change_request` | Takes back a change that waits for the customer's OK. |
| `set_extras` | Catalog items a customer can add by themselves. Confirmed only. |

## Contract and money

| Tool | Notes |
| --- | --- |
| `get_contract` / `save_contract` / `send_contract` | Read it (`contract_id` for an earlier version), fill in the legal details or the text, send it. The customer signs on their page. Contract stage only. |
| `contract_back_to_offer` | Cancels an unsigned contract so the terms can change. Ask first. |
| `postpone_payment` | Another day for a payment that is due. |
| `refund_payment` | Records money given back. Cannot be undone from here: ask first. |
| `get_statement` / `get_survey` | The final statement of a Closed event, and the customer's answers after it. |

## The floor plan of one event

| Tool | Notes |
| --- | --- |
| `get_event_floor_plan` | How the tables stand for this event in one of its spaces, every item with its id and position. |
| `save_event_floor_plan` | Changes it for this event only: `change_items`, `add_items` and `remove_item_ids` together, or one of `arrange_for_guests` (+ `style`), `items` (the whole plan) and `back_to_layout`. The items are written as in `save_layout`. |

## Guests and tasks

| Tool | Notes |
| --- | --- |
| `list_guests` / `save_guests` / `update_guest` / `remove_guest` | The guest list: answers, dishes, dietary needs and tables. Each invitation has its own link. |
| `set_final_numbers_by` / `confirm_final_number` | When the customer gives the final number, and making it final (the order follows). |
| `list_tasks` / `save_task` / `finish_task` / `remove_task` | What has to be done before the day. A person is told when they get one. |
| `get_workload` | What each coordinator carries. Managers and owners. |

## The summary

| Tool | Notes |
| --- | --- |
| `update_event_summary` | Production contact, billing contact and number of children. The rest of the summary comes from the event. |
| `save_outside_supplier` | Someone the customer brings: closed or not, and the technical approval of a show. |
| `save_promise` | A promise to the customer (also from a message, with `message_id`), or a sales note for the production. |
| `remove_from_summary` | Takes a promise, a note or a supplier off. Cannot be undone: ask first. |
| `ask_missing_details` | One message to the customer that asks for everything missing they can answer. Goes out at once. |
| `answer_event_questions` | Answers to the questions of the production (`brief.questions` in `get_event`), by `key`. `kind` says what fits. `null` takes one off. |
| `note_on_dishes` | A note for the team on single dishes of one event, by `line_id` and `dish_id` from `brief.served`. `null` takes it off. |

## Conversation

| Tool | Notes |
| --- | --- |
| `send_message` | Free text, only inside the 24-hour window. |
| `send_template` | Any time. Keys: `first_reply`, `book_call`, `ask_details`, `offer`, `offer_reminder`, `lunch_reminder`, `payment_link`, `event_update`, `thank_you`, `contract`, `final_number`, `menu_reminder`, `brief_form`, `visit_reminder`, `survey`. Each only while what it says is true (`quick_actions` in `get_event`). |
| `send_offer` | Lead or Offer, total above zero, day, hours and guests known. Holds the space; optional `text` above the link. |
| `extend_hold` | Offer only; 24 hours unless `hours` is given. |

## Customers

| Tool | Notes |
| --- | --- |
| `create_customer` | Add a customer to an account without an event: `name`, `kind`, `phone`, and `company`, `email`, `language`. Give `place_id` or `account_id` when you work in several accounts. A known phone is refused. |
| `update_customer` | Change name, company, kind, phone, email or language. An empty company or email removes it. |

## Settings

For the agent of an owner or a manager, with "May change settings" switched on (`can_change_settings`). Otherwise they answer `error.agent_setup_off`. A `save_…` tool adds when given `place_id` and changes when given the record's id: then only what is passed changes, `null` removes a number and an empty list removes a list. `save_layout` always takes the `space_id`, and the `layout_id` to change one. Texts take both languages (`name_en`, `name_he`).

| Tool | Notes |
| --- | --- |
| `update_place` | Name; `color` (its background on the Overview); profile: `about_en`/`about_he`, `occasions`, `min_guests`, `max_guests`, `price_per_person_from`/`to`, `event_days` (0 = Sunday), `opens_at`, `closes_at`; policy: `deposit_percent`, `offer_holds_space_hours`, `free_cancel_hours_before_start`, `prices_include_vat`, `lead_holds_date_hours`, `final_number_days_before`, `discount_limit_percent`; `capabilities`, `auto_messages`, and `call_hours` (when customers can book a call); `default_language`, `week_starts_on` (0 or 1), `questions` of the production, and `open` (false closes the place). Contract: `contract_confirms` (SIGNATURE, SIGNATURE_AND_DEPOSIT), `contract_text_en`/`he` (`null` = the example text), `contract_place_name`/`number`/`address`. Web page: `page_published`, `page_tagline_en`/`he`, `page_address_en`/`he`, `page_phone`, `page_email`, `page_website`, `page_instagram`, `page_highlights`, `page_show_prices`. Kosher: `kosher_kitchen` (KOSHER, NOT_KOSHER), `kosher_level` (REGULAR, MEHADRIN), `kosher_certificate`, `kosher_by_one_time_permit`, `kosher_permit_days_ahead`. |
| `add_place_media` / `remove_place_media` | A photo or video of the place's public web page, by its https address. |
| `update_media` | The caption or the `position` (1 = cover) of a photo or video: `space_id`, with `layout_id` for a layout, or neither for the web page. |
| `rename_account` | The name of the business that groups the places. For someone who works in all of them. |
| `add_place` | Add a place to an account (`account_id`, `name`), empty or copied from `copy_setup_from_place_id`. |
| `save_space` / `remove_space` | `capacity`, `standing_capacity`, `min_guests`, `min_spend`, `description_en`/`he`, `features`, `includes_space_ids` (a joined space), `price`, `unit` (FIXED or PER_HOUR), `active`; the room's size (`width_m` + `length_m`), `setup_minutes`, `cleanup_minutes`, `min_spend_by_weekday` (`[{ weekday, min_spend }]`), its own `days` and `opens_at` + `closes_at`, `team_note`. `layouts` (`[{ en, he }]`) is the whole list of names: a layout left out is removed with its plan and photos, so use `save_layout` for one layout. |
| `save_layout` / `remove_layout` | A layout of a space: `space_id`, and `layout_id` to change one. `position` among the layouts, name, `style` (ROUNDS, LONG_TABLES, BOARDROOM, U_SHAPE, THEATRE, CLASSROOM, COCKTAIL, CUSTOM), `max_guests`, description, `show_plan_to_customer`. The floor plan: `arrange_for_guests` (not for CUSTOM) or `items`, never both; each replaces the whole plan. `room_width_m` + `room_length_m` set the room. `partly_outside_the_room` in the answer counts what does not fit. |
| `add_space_media` / `remove_space_media` | A photo or video of a space, or of one layout with `layout_id`: `url` (public `https`), `kind` (IMAGE or VIDEO), `caption_en`/`he`, `cover` to put it first. Up to 24 in a gallery. Remove by `media_id` from `get_space`. |
| `save_dish` / `remove_dish` | A dish of a place: `place_id` to add, `dish_id` to change. `name_en` / `name_he`, `description_en` / `description_he`, `kosher` (MEAT, DAIRY, PARVE, NOT_KOSHER; null = not marked), `diet`, `allergens`, `station` (COLD, HOT, GRILL, PASTRY, BAR), `photo_url`, `active`. A change reaches every menu that has the dish. Removing leaves it on the menus as a dish written there. |
| `dishes_from_menus` | Once for a place: makes its dishes out of what its menus already serve, one for each name. Nothing changes for customers or on orders. |
| `save_menu` | A menu, or a whole meal (`type: MEAL` with `courses`, each with its own `choose` and `over_price`, and a `course` on every option): `type`, name, `price`, `choose`, `over_price`, and `options` (each a dish of the place by `dish_id` with only `extra_price`, or written here with `extra_price`, `diet`, `description_en` / `description_he` and `photo_url`). The list replaces the stored one. |
| `save_catalog_item` / `remove_catalog_item` | `category`, name, description, `unit`, `price`, `suggest_for` (occasions), `active`. |
| `get_prices` | The price table of a place, for every event or one `event_type_id`: regular, weekend, holiday and other kinds of days. Everyone may read it. |
| `set_price` | One price: `catalog_item_id` (and `option_id` for a dish that costs extra) or `space_id`; `day` (WEEKEND, HOLIDAY or an id) and `event_type_id` narrow it. `null` takes a typed price off. Existing events do not change. |
| `save_price_days` | A kind of day: `weekdays`, `holidays`, `dates`, and `percent` for food and drinks. `remove` is only for the place's own kinds. |
| `save_general_event` | What an event without a type starts with, and what types follow: `sections`, `tasks`, `fire`, payment `schedule`, `cancel_steps`, `cancel_note`. |
| `save_policy` / `remove_policy` | Add or change a named policy of a place (`policy_id` REGULAR for the one every place has): payment `schedule`, `cancel_steps`, `offer_holds_space_hours`, `final_number_days_before`, `discount_limit_percent`, `confirmed_by`, and `use_in` (the event types that use it). Or remove one, not Regular: the event types that used it go back to Regular. |
| `save_event_type` / `remove_event_type` | `policy_id` (the policy it uses; REGULAR for the place's own). `as_in_general` (the parts that follow the General event), `tasks` (its steps), `fire`, payment `schedule`, `cancel_steps`, `cancel_note`. Name, `occasions`, `min_guests`, `max_guests`, `active`, and `sections` (the whole list, in order): each with `key`, name, `kind`, `default_unit`, `shown_to_customer`, `customer_can_choose`, `counts_in_total`, `room_hire`, `default_lines` (`catalog_item_id`, `per_guest`, `option_of_choice_en`/`he`, `suggested`) and `default_agenda` (`time`, `title_en`/`he`). A key of the section library or of a stored section starts from it. Leave `sections` out to keep them. |

**Plan items** (`items` in `save_layout`): `kind` (ROUND, RECT, HIGH_TOP, CHAIR, CHAIR_ROW, SOFA, STAGE, DANCE_FLOOR, BAR, BUFFET, SCREEN, DJ, DOOR, PILLAR, PLANT, TEXT), `x` and `y` (the middle, in centimetres from the room's top-left corner), and optionally `w`, `h`, `r` (degrees clockwise), `seats`, `seating` (RECT only: AROUND, SIDES, ONE_SIDE) and `label`.

## The team

With the Team switch on for this agent (`can_manage_team` in `list_places`), which is separate from settings. Otherwise they answer `error.agent_team_off`. Only when the user themself asks, with a yes before each change.

| Tool | Notes |
| --- | --- |
| `get_team` | Who is on the team of an account: role, places, whether they can sign in. |
| `invite_person` | `name`, `email`, `role` (OWNER, MANAGER, SALES, PRODUCTION, STAFF, KITCHEN), and `every_place` or `place_ids`. The address can sign in from then on; no email goes out. |
| `update_person` | Name, role, places, language, email, or `active: false` to stop them for a while. |
| `remove_person` | Off the team for good. Their open events go back to the new leads. |

Spots operators, and the switches of an agent, are managed in the app only.

## Local playground only

`customer_send_message`, `customer_choose_option`, `customer_pick_menu`, `customer_move_menu`, `customer_accept_offer`, `customer_answer_questions`, `customer_pay`, `customer_answer_change`, `customer_save_meal_choices`, `customer_choose_date`, `customer_choose_meeting`, `customer_book_call`, `customer_cancel_meeting` act as the customer. The hosted server does not offer them.
