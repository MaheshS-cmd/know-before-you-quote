# Know Before You Quote

**Tonight's rate picture, posted to the floor three times a day.** Revenue keeps four small tables: tonight's position against the goal, our rates and floors by room type, the comp set's public rates for tonight, and last week against the comp set. At 15:00, 19:00 and 22:00, a Power Automate flow reads them and posts one message to a Teams channel. The front office and the duty manager check it before quoting a walk-in, pricing the last rooms or offering an upgrade. Built with Excel Online, Microsoft Teams and Power Automate.

> [!NOTE]
> **Read this first: what this is, and its limits**
>
> - **A portfolio build on a fictional resort** (Halcyon Cay, Nassau, 320 rooms) on a Microsoft 365 Business Basic trial. Every hotel, rate and comp set figure is invented. The comp set report follows the usual weekly benchmarking layout, but it is not STR data.
> - **It shows numbers; it doesn't decide anything.** Rates, floors and upgrade calls stay with Revenue. The flow carries them to the people at the desk, with no calculations of its own.
> - **It isn't connected to a PMS, revenue system or rate shopper.** Revenue updates the workbook each morning, in about five minutes. In a hotel, those tables would be fed from those systems.

<table>
  <tr>
    <td width="50%"><img src="images/teams-post.png" alt="The Tonights Rates post in Microsoft Teams on desktop: four tables"></td>
    <td width="50%"><img src="images/phone-post.png" alt="The same post in Teams on a phone"><br><br><img src="images/phone-table-view.png" alt="The comp rates table opened in table view on a phone"></td>
  </tr>
  <tr>
    <td>The post in Teams on desktop</td>
    <td>On a phone, and one table opened in table view</td>
  </tr>
</table>

## Why this problem

In most hotels, the people who sell the last rooms of the night are not the people who set the rates. Revenue works from the revenue system, the STR report and a rate shopper, mostly in office hours, and that data rarely goes beyond the revenue and leadership teams. After the revenue office closes, pricing decisions fall to the front desk and the duty manager:

| Decision on the floor | What they need to know | What they usually have |
|---|---|---|
| A walk-in asks for tonight's rate | BAR, the lowest rate Revenue would accept, and what the hotels nearby are charging | The rate in the PMS, and a call to Revenue if someone answers |
| Pricing the last few rooms | How close tonight is to its goal, and whether competitors are already sold out | Rooms left in the PMS, or a phone round of nearby hotels |
| An upgrade at check-in | Which room types Revenue wants to keep for sale tonight | The inventory screen and instinct |
| Discount to fill, or hold the rate | How we have been trading against the comp set | Nothing: the STR report stays with Revenue |

Without that picture, the desk falls back on one of two habits. It discounts to fill, selling below what the hotel would have accepted, or it holds the rate while the rooms stay empty and the competitors sell out. Both cost money, and neither shows up until the next week's STR report.

Know Before You Quote adds no new system and no calculations. It takes what Revenue already knows and puts it in front of the people making the call, in the channel they already use, at the times the calls get made. The design draws on my front office and duty manager experience; the gap is common across the industry.

## How it works

1. **Revenue updates the workbook each morning:** tonight's position and goal, rates and floors by room type, which room types are open for upgrades, and the morning's rate shop. Once a week, they paste in the comp set report.
2. **At 15:00, 19:00 and 22:00 Nassau time**, the flow reads the four tables: before the check-in peak, when walk-ins and same-day calls pick up, and before late arrivals.
3. **It posts one message** to the Tonights Rates channel: four tables, stamped with Nassau time.
4. **The floor reads it before quoting.** The Updated row shows how fresh Revenue's numbers are.

| Table in the post | What the floor reads off it |
|---|---|
| Tonight | Stay date, rooms left, sold so far against tonight's goal, Revenue's note, when Revenue last updated it |
| Our rooms | Per room type: rooms left, BAR, lowest rate to accept, whether upgrades into it are open |
| Comp set tonight | This morning's public rates at five comp hotels, with ours on top |
| Last week against the comp set | Occupancy, ADR and RevPAR against the comp set, with the index (100 = fair share) |

## At a glance

| Item | Detail |
|---|---|
| Built with | Excel Online (Business), Microsoft Teams, Power Automate (Microsoft 365 Business Basic trial) |
| Licensing | Standard connectors only; no premium Power Automate licence |
| Flow | 1 scheduled cloud flow: a trigger and 9 actions, no loops, branches or custom code |
| Schedule | 15:00, 19:00 and 22:00, US Eastern time (Nassau) |
| Data | 4 Excel tables in one workbook; 320 rooms, 5 room types, 5 comp hotels |
| Who owns it | Revenue keeps the numbers; the front office and the duty manager use them |

## How it's built

| Steps | What they do |
|---|---|
| Three times a day | Starts the flow at 15:00, 19:00 and 22:00 Nassau time |
| Get tonight → Get rooms → Get comp rates → Get comp set | Read the four Excel tables |
| Tonight table → Rooms table → Comp rates table → Comp set table | Turn each into an HTML table, keeping only the columns the floor needs |
| Post the board | Posts all four tables as one message from the Flow bot |

<img src="images/flow-canvas.png" width="300" alt="The Know Before You Quote flow in Power Automate: a trigger and nine actions in one column">

## Where the data would come from in a hotel

| Table | In this build | In a hotel |
|---|---|---|
| Tonight | Typed by Revenue | PMS on-the-books figures, plus the day's budget or forecast |
| Our rooms | Typed by Revenue | PMS availability; BAR and the floor from the revenue system |
| Comp rates | Invented, in a rate shopper's format | A rate shopper's daily export |
| Comp set | Invented weekly report | The weekly STR report. It covers dates already past; STR's forward-looking report shows the comp set's occupancy on the books, never competitor rates |

## Limitations

| Limitation | What would fix it |
|---|---|
| Only as fresh as Revenue's morning update | Feed the tables from PMS, revenue system and rate shopper exports; the Updated row shows staleness until then |
| On Teams mobile in dark mode, the tables show white backgrounds in the post; they read fine once opened in table view | An Adaptive Card version styled for both themes |
| No alert if the flow fails (for example, the workbook is open in desktop Excel, or a connection expires) | An error branch that tells the duty manager |
| Public rates only: nobody can see a competitor's floor or LRV, and the comp set report only covers past weeks | None; that's the market data available |
| In this build the workbook sits in the channel's files, so the team can open the full data | Keep the workbook in a Revenue-only folder; the post shares only what Revenue chooses |

## Future scope

- **Automatic feeds:** the rate shopper's daily file and PMS exports landing in a folder, filling the tables with no typing.
- **Comp set occupancy on the books** for tonight and the next seven days, from STR's forward-looking report.
- **A post when something changes:** a competitor sells out, or a room type drops to its last few rooms.
- **An on-demand button** for the duty manager to pull the board at any hour.

## How a hotel would measure it

A four-week trial with the duty managers, compared with the four weeks before, using reports the hotel already has:

1. Walk-ins and same-day bookings sold below Revenue's lowest rate (the PMS rate override report).
2. After-hours calls to Revenue asking what to sell at.
3. Rooms left empty at midnight on nights the comp set was still selling.
4. The average rate of walk-ins and same-day bookings.

## Files

| File | What it is |
|---|---|
| `flow/know-before-you-quote-definition.json` | The flow: trigger and 9 actions, with every ID replaced by a placeholder |
| `sample-data/halcyon-cay-tonights-rates-data.xlsx` | The workbook the flow reads: four tables and the weekly comp set report |
| `images/` | Screenshots |

---

**Hospitality automation portfolio:** three projects built on the same fictional resort, Halcyon Cay.

1. [Every Change Confirmed](https://github.com/MaheshS-cmd/every-change-confirmed): closed-loop event change alerts, built with n8n
2. [Ask Once](https://github.com/MaheshS-cmd/ask-once): in-room guest requests, built with Power Automate
3. [Know Before You Quote](https://github.com/MaheshS-cmd/know-before-you-quote): tonight's rates and the comp set for the front office and duty manager, built with Power Automate *(this project)*
