# Kingdom Turn

Run a PF2e Kingmaker kingdom turn from Discord, between sessions. Players roll kingdom activities with the kingdom's real modifiers. The GM approves the changes from a DM, and Foundry applies them the next time a GM opens the world.

## What you need

- A Pathfinder 2e world with **PF2e Kingmaker Tools** active and a kingdom set up on the party.
- The setting **Sync the Kingmaker kingdom to Discord** turned on (module settings). It is on by default.
- A GM opens the world once so the kingdom syncs. After that, Discord uses what was last synced.

Discord Roller reads the Kingmaker Tools sheet and makes small changes to it. It never replaces the sheet.

## Commands

| Command | Who | What it does |
|---|---|---|
| `/kingdom status` | anyone in a linked channel | Shows the kingdom: level, size, Control DC, Unrest, Fame, Resource Points and Dice, commodities, consumption and ruin, and what Discord doesn't apply. |
| `/kingdom roll` | linked players and GMs | Rolls a kingdom activity. |
| `/kingdom collect` | GM | Rolls the resource dice and collects lumber, luxuries, ore and stone from worksites. |
| `/kingdom upkeep` | GM | Adds the turn's Unrest increase and pays consumption. |
| `/kingdom event` | GM | Rolls the event check. The card and the GM DM name the event. |
| `/kingdom eventroll` | linked players and GMs | Rolls a check against this turn's event or an ongoing event. |
| `/kingdom turn` | anyone in a linked channel | Reposts the turn tracker. |
| `/kingdom endturn` | GM | Ends the turn. |

## Rolling an activity

`/kingdom roll` takes:

| Option | Description |
|---|---|
| `activity` (required) | Picked from autocomplete. Only activities your kingdom allows are listed. |
| `skill` (required) | Only skills the activity accepts, and that your kingdom is trained enough to use. |
| `group` | The group you negotiate with, for diplomacy activities. |
| `leader` | The leader performing it, listed as "Ruler: Valeros". Leave it out to roll as the role your character holds. Vacant roles can't be picked. |
| `modifier` | Situational bonus or penalty, −20 to +20. |
| `secret` | Only the GM sees the result. |

- The roll uses the kingdom's modifier for that skill and is judged against the right DC at once: the Control DC, or the group's negotiation DC. The public card shows the outcome and its text, never the DC.
- Some activities have no fixed DC (scouting, for example). The GM sets it with **Set DC** in the DM, like any other roll.
- Activities from V&K Kingdom Turn Helper appear when they are enabled in Kingmaker Tools.
- The card, the GM DM and Foundry chat name the leader who rolled, for example "Collect Taxes (Trade) · Ruler: Valeros". A GM with no character who leaves out `leader` rolls with no leader.
- Turns are not enforced. If someone rolls a once-per-turn activity again, the GM gets a DM noting "already done this turn". If a leader makes a second kingdom roll in the same turn, the DM says so ("Ruler (Valeros): 2nd kingdom roll this turn"). Both DMs come even when there is nothing to apply.
- Naming the leader doesn't change the modifier: leader-specific bonuses (Kingmaker Tools' leadership-modifier mode) aren't applied.

## The GM DM and Apply buttons

Each roll with something to change sends the GM a DM. It shows the outcome and an **Apply** button for each change in the outcome text, plus **Apply all**:

- Unrest, Fame, Resource Points, Resource Dice, commodities and ruin
- Creative and Supernatural Solutions
- the outcome's bonuses and penalties, added to the kingdom's modifiers

Dice amounts, such as "gain 1d4 Unrest", are rolled when you click Apply. The DM shows each change as waiting, applied or failed. Foundry applies them within a minute of a GM having the world open. Ruin that goes past its limit is handled like Kingmaker Tools does: it resets and the penalty goes up by one.

If an outcome has nothing to apply, there is no DM.

## Reroll (Fame)

While the kingdom has Fame, a **Reroll (Fame)** button appears under the roll. It spends 1 Fame and the new roll replaces the old one. The person who rolled, or a GM, can use it.

- Fortune activities can't be rerolled.
- A roll can only be rerolled once, and not after its effects were sent to Foundry.
- Hero Point rerolls don't apply to kingdom rolls.

## The turn steps (GM)

- **Collect:** rolls your resource dice and queues the Resource Points plus lumber, luxuries, ore and stone, as Kingmaker Tools does: one per worksite, plus one per worksite on a matching resource hex. Collecting gives no Food. Feats that add resource dice or luxuries count. When Kingmaker Tools' setting for settlements generating resource dice is on, the dice from your settlements count too. Gains are capped by your storage, which includes the storage of built structures. With Kingmaker Tools set to read the realm from the Kingmaker module, the worksites and size come from its map. Anything Discord can't count is named on the card, such as a tile-based realm (the sheet's numbers are used).
- **Upkeep:** queues the turn's Unrest increase and pays consumption from your Food. Consumption is worked out as Kingmaker Tools does: the sheet's consumption plus armies, consumption modifiers and each settlement's consumption, minus farmlands and food sources. If there isn't enough Food, the DM offers **gain 1d4 Unrest**. Buying the Food with Resource Points is your call, in Foundry. Any part of the Unrest increase that can't be worked out is named on the card.
- **Event:** rolls a flat d20 against the event DC and posts the result. With no event, the turns-without-event counter goes up. With an event, it resets, the card and the GM DM name the event, and the DM has buttons to run it. See Event checks below.
- **End turn:** queues the end-of-turn changes: next turn's Resource Points, dice, Fame, commodities and consumption become this turn's, Creative and Supernatural Solutions reset, and modifiers with a duration tick down.

## Structures and settlements

- Bonuses from the structures in the **active settlement** count in kingdom checks, as Kingmaker Tools works them out. The capital's bonuses count too when Kingmaker Tools' **include capital item modifier** setting is on. Stacking and the size cap follow Kingmaker Tools.
- Only built structures count: paid for and not slowed.
- The Ruler gets the ruler bonus from structures on the Ruler's leadership activities.
- The GM DM names the settlement used.
- Settlement consumption, settlement resource dice (when Kingmaker Tools' setting is on) and settlement storage count in upkeep, collect and storage.
- `/kingdom status` shows storage for each commodity.
- Discord only reads settlements. Building and changing structures stay in Foundry.

## Event checks

- `/kingdom event` names the event on the card and in the GM DM. The DM has **Ping <leader>**, which pings the leader of the event's first stage, and, for continuous or settlement events, **Add as ongoing event**.
- Roll the check with `/kingdom eventroll`:

| Option | Description |
|---|---|
| `event` (required) | This turn's event or an ongoing event. An event that is no longer current is refused. |
| `skill` (required) | A skill the event's current stage allows. |
| `leader` | The leader rolling. Leave it out to roll as the role your character holds. |
| `modifier` | Situational bonus or penalty, −20 to +20. |
| `secret` | Only the GM sees the result. |

- The DC is the Control DC plus the event's modifier.
- The roll includes the event's own modifiers, the leader event bonus when the roller holds the leader role for that stage, and the structure event bonus. The card lists them.
- The outcome and Apply buttons work as for activities.
- For an ongoing event, the GM DM has **Next stage** and, on the last stage, **Resolve**. Resolve shows as Kingmaker Tools shows it: for a one-time event, and for a continuous event only when the outcome ends it.
- Discord doesn't move an event's stage by itself. The GM presses the button.

## Costs

- Costs written in an activity's description, such as Claim Hex or Establish Work Site, appear in the GM DM as **Cost: ...** buttons.
- When there are several ways to pay, for example by terrain, each is an option. Pick the one that applies.
- Costs are never applied by **Apply all**. You may have paid already in Foundry.
- Claiming the hex or building the work site is still done in Foundry.

## "Choose one" outcomes

- When an outcome says to choose one of several effects and the text splits clearly, the GM DM shows **Option 1** and **Option 2** buttons. Applying one marks the others as not chosen.
- When Discord can't tell where the choices split, each alternative gets its own button. The DM adds a note: "check the outcome text: it may be a choice". Apply only the one you want.
- **Apply all** skips choices.

## Turn tracker

- One message per turn in the channel. It updates as steps happen: upkeep, collect, commerce activities (Collect Taxes, Improve Lifestyle, Trade Commodities), other activities listed by leader with outcome icons, the event and end turn.
- It is posted at the first kingdom action of a turn. `/kingdom turn` reposts it, for example if it scrolled away.
- Secret rolls show 🤫 until the GM reveals them.
- The tracker only shows progress. It doesn't stop anyone from rolling.

## What you still do in Foundry

The DM marks these as "apply in Foundry". They have no button:

- XP
- Effects where you pick an amount (the "gain some amount" kind)
- Building structures, paying their costs, claiming hexes, settlement changes and army activities
- Leveling the kingdom and choosing feats

## Limits

- **Modifiers are not complete.** The roll includes ability and proficiency, invested leaders, vacancies, Unrest, ruin penalties, structure bonuses and your custom modifiers when they depend only on skill, ability, phase or activity. It leaves out **feat and feature bonuses**, leadership-modifier mode, army penalties and any custom modifier using other conditions. `/kingdom status` lists these under **Not applied by Discord**. Add a missing bonus with the `modifier` option.
- With **Automate Stats** on in Kingmaker Tools (the default), ability scores, skill ranks and ruin thresholds are worked out from your charter, heartland, government, features and feats, as Kingmaker Tools does. With it off, the numbers typed on the sheet are used.
- A settlement event is tied to the active settlement when you add it. Its structure bonus comes from the current active settlement.
- "Choose one" is found from the outcome's text. If the wording is unusual, the choice may not be split into options. The DM warns when it suspects one.
- The kingdom is only as current as the last sync. A GM has to open the world for changes made in Foundry to reach Discord.
- If the party has more than one kingdom sheet, the first one is used.
