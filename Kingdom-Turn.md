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
| `/kingdom event` | GM | Rolls the event check. |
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

- **Collect:** rolls your resource dice and queues the Resource Points plus lumber, luxuries, ore and stone, as Kingmaker Tools does: one per worksite, plus one per worksite on a matching resource hex. Collecting gives no Food. Feats that add resource dice or luxuries count. With Kingmaker Tools set to read the realm from the Kingmaker module, the worksites and size come from its map. Anything Discord can't count is named on the card: resource dice from settlements, a tile-based realm (the sheet's numbers are used), settlement storage.
- **Upkeep:** queues the turn's Unrest increase and pays consumption from your Food. Consumption is worked out as Kingmaker Tools does: the sheet's consumption plus armies and consumption modifiers, minus farmlands and food sources. Settlement consumption depends on the structures in each settlement, so Discord doesn't count it and says so on the card. If there isn't enough Food, the DM offers **gain 1d4 Unrest**. Buying the Food with Resource Points is your call, in Foundry. Any part of the Unrest increase that can't be worked out is named on the card.
- **Event:** rolls a flat d20 against the event DC and posts the result. With no event, the turns-without-event counter goes up. With an event, it resets and the GM DM shows a random event to run.
- **End turn:** queues the end-of-turn changes: next turn's Resource Points, dice, Fame, commodities and consumption become this turn's, Creative and Supernatural Solutions reset, and modifiers with a duration tick down.

## What you still do in Foundry

The DM marks these as "apply in Foundry". They have no button:

- Ongoing events and XP
- Effects where you pick an amount (the "gain some amount" kind)
- Building structures, claiming hexes, settlement changes and army activities
- Leveling the kingdom and choosing feats

## Limits

- **Modifiers are not complete.** The roll includes ability and proficiency, invested leaders, vacancies, Unrest, ruin penalties and your custom modifiers when they depend only on skill, ability, phase or activity. It leaves out **structure bonuses, feat and feature bonuses**, leadership-modifier mode, army penalties and any custom modifier using other conditions. `/kingdom status` lists these under **Not applied by Discord**. Add a missing bonus with the `modifier` option.
- With **Automate Stats** on in Kingmaker Tools (the default), ability scores, skill ranks and ruin thresholds are worked out from your charter, heartland, government, features and feats, as Kingmaker Tools does. With it off, the numbers typed on the sheet are used.
- **Commodity storage** uses the base storage for the kingdom's size. Warehouses and other storage structures aren't counted, so gains above the base storage are capped. Raise the commodity in Foundry if your storage is bigger.
- Settlement consumption and resource dice from settlements aren't counted (they depend on each settlement's structures). The cards name them.
- The kingdom is only as current as the last sync. A GM has to open the world for changes made in Foundry to reach Discord.
- If the party has more than one kingdom sheet, the first one is used.
