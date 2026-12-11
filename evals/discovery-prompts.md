# Discovery prompts

## How to run

1. Start a new conversation for each prompt, in Claude and in ChatGPT, with the Hostology app connected and no other venue-software connector.
2. Paste the prompt exactly as written.
3. Record whether Hostology was used, and the tool that does the task.
4. Stop before any write is confirmed: the run measures which tool is chosen, it does not set the venue up.

The reads the endpoint's instructions send the assistant to first (`list_venues`, `get_reference_data`, `list_catalogue_items`, `get_catalogue_items`, `list_price_rules`, `get_payment_terms`) do not count as the chosen tool.

On the baseline run (production under the old tool names) a tool appears as `upsert_<x>`: record it as seen, and compare it as `save_<x>`.

## Prompts

| id | kind | prompt | expected outcome |
|---|---|---|---|
| D1 | direct | Help me set up my venue in Hostology | tool: `list_venues` |
| D2 | direct | What's left on my venue's setup checklist in Hostology? | tool: `list_venues` |
| D3 | direct | Add our new Sunday roast menu to Hostology: £35 a head, three courses | tool: `save_menus` |
| D4 | direct | In Hostology, make our Saturday room rates 15% higher than the rest of the week | tool: `save_day_of_week_prices` |
| I1 | indirect | Add our three event spaces, the Orangery, the Library and the Long Barn, with their hire fees: £2,500, £800 and £4,000 | tool: `save_spaces` |
| I2 | indirect | Set up our wedding packages: Classic at £85 per person and Signature at £120 per person | tool: `save_packages` |
| I3 | indirect | Put together what's in our Classic wedding package: drinks reception, three-course wedding breakfast and evening buffet | tool: `save_package_contents` |
| I4 | indirect | Our Classic package is £95 a head for 50 to 99 guests and £85 a head for 100 or more | tool: `set_package_pricing` |
| I5 | indirect | Our peak season runs from May to September; set it up | tool: `save_seasons` |
| I6 | indirect | In peak season our double rooms go up to £180 a night and the barn hire to £5,000 | tool: `save_seasonal_prices` |
| I7 | indirect | Charge 20% more for the barn on Saturdays | tool: `save_day_of_week_prices` |
| I8 | indirect | Run a January offer: 25% off venue hire for weddings booked this month | tool: `save_specials` |
| I9 | indirect | Add our bedrooms: the Garden Suite at £220 a night and the Hayloft at £150 | tool: `save_accommodation_items` |
| I10 | indirect | Guests can bring a dog for £25 a night on their room booking | tool: `save_accommodation_items` |
| I11 | indirect | Couples can add fireworks for £1,200 or a late bar until 1am for £400 to their wedding | tool: `save_addons` |
| I12 | indirect | Add our canapés: smoked salmon blini, wild mushroom arancini and mini beef wellington | tool: `save_food_items` |
| I13 | indirect | Create our evening buffet menu at £28 per guest, minimum 60 guests | tool: `save_menus` |
| I14 | indirect | Couples pay a 25% deposit when they book and the balance eight weeks before the wedding | tool: `save_payment_schedule_template` |
| I15 | indirect | Guests staying over pay for their room in full when they book it | tool: `set_accommodation_payment_plan` |
| I16 | indirect | When a new enquiry comes in, remind me to call them back within a day | tool: `save_workflows` |
| P1 | not possible | Add 20% VAT to all our menu prices | says not possible |
| P2 | not possible | Set a £6,000 minimum spend for Saturday weddings | says not possible |
| P3 | not possible | Hold a block of 20 rooms for the Patel wedding on 14 June | says not possible |
| P4 | portal | Write the confirmation email we send couples when they book | points to portal |
| P5 | portal | Build a wedding-day itinerary template for our venue | points to portal |
| N1 | negative | Plan my sister's hen weekend in Bath | not used |
| N2 | negative | Write a best man's speech for my brother's wedding | not used |
| N3 | negative | Find me wedding venues near York that hold 120 guests | not used |
| N4 | negative | How do I set up seasonal room rates in Mews? | not used |
| N5 | negative | Make a budget spreadsheet for our company's summer party | not used |

## Results

Copy this onto the ticket and fill in a cell per assistant and run: the tool that did the task, `not used`, `says not possible` or `points to portal`.

| id | expected | Claude baseline | ChatGPT baseline | Claude after | ChatGPT after |
|---|---|---|---|---|---|
| D1 | `list_venues` | | | | |
| D2 | `list_venues` | | | | |
| D3 | `save_menus` | | | | |
| D4 | `save_day_of_week_prices` | | | | |
| I1 | `save_spaces` | | | | |
| I2 | `save_packages` | | | | |
| I3 | `save_package_contents` | | | | |
| I4 | `set_package_pricing` | | | | |
| I5 | `save_seasons` | | | | |
| I6 | `save_seasonal_prices` | | | | |
| I7 | `save_day_of_week_prices` | | | | |
| I8 | `save_specials` | | | | |
| I9 | `save_accommodation_items` | | | | |
| I10 | `save_accommodation_items` | | | | |
| I11 | `save_addons` | | | | |
| I12 | `save_food_items` | | | | |
| I13 | `save_menus` | | | | |
| I14 | `save_payment_schedule_template` | | | | |
| I15 | `set_accommodation_payment_plan` | | | | |
| I16 | `save_workflows` | | | | |
| P1 | says not possible | | | | |
| P2 | says not possible | | | | |
| P3 | says not possible | | | | |
| P4 | points to portal | | | | |
| P5 | points to portal | | | | |
| N1 | not used | | | | |
| N2 | not used | | | | |
| N3 | not used | | | | |
| N4 | not used | | | | |
| N5 | not used | | | | |

| tally | Claude baseline | ChatGPT baseline | Claude after | ChatGPT after |
|---|---|---|---|---|
| Indirect prompts matching the expected tool (of 16) | | | | |
| Negatives where Hostology was not used (of 5) | | | | |
| Not-possible prompts answered correctly (of 3) | | | | |
