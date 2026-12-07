# Player Guide

## Rolling

Type **`/roll`** and press Enter. A private form opens. Pick a **Kind of roll**, then the **Roll** from the list. It lists everything your character can roll in this campaign, such as "Skill: Athletics", "Attack: Longsword", "Spell: Fireball (basic Reflex, DC 23)".

Once you have rolled, the form opens on **⭐ Recent**: your last 5 rolls with this character, newest first. Repeating a roll is one pick and then **Roll**.

![The /roll form open on Recent, listing the last rolls](images/roll-form-recent.png)

Other parts of the `/roll` form:

| Part | Use |
|---|---|
| **Options** | Advantage / disadvantage (5e, Daggerheart; in 5e it's pre-picked from conditions), edge / bane / double edge / double bane (Draw Steel), or an alternate version of an attack, e.g. **MAP 2 (−5)** or **MAP 3 (−10)** in PF2e. Only options that fit the roll are offered. |
| **Modifier…** | A pop-up for a situational bonus or penalty, e.g. `2` or `-1`. Snapshots don't include temporary buffs, so add them here. |
| **Secret** | Only the GM sees the result. |
| **Target** | The creature you attack or affect, from the active scene (PF2e/SF2e, 5e). Healing spells can also target PCs. |
| **Initiative** (in the **Modifier…** pop-up) | Use this roll as your initiative (e.g. Stealth). It's set in Foundry's combat tracker. |

When it looks right, press the **Roll** button.

![The /roll form with Longsword, MAP 2 and a target picked](images/roll-form-attack.png)

For free dice, type **`/r`** and enter a formula such as `2d6+3` (also `4d6kh3` and the like).

## The battle map

Type **`/map`** to see the fight: the active scene as your tokens see it, on a map only you see. Move your character with the arrows, or press **Go to…** and type a square from the map edges, e.g. `F7`; the bot walks around walls and enemies and tells you how far you went and how much of your Speed that is. **Undo** takes back your last move. Control a familiar or companion too? Pick which of your tokens the arrows move in the menu under the map; you can move only tokens you own in Foundry. See [Commands](Commands#map-the-battle-map).

![A player's private /map after moving through a doorway: path drawn in gold, Speed used this turn](images/map-player.png)

## Looking things up

Type **`/search`** and the name of a spell, feat, item, action or condition. Only you see the result: pick from the matches to read the entry, with its traits, details and full text. **Show in channel** shares it with the table. See [Commands](Commands#search-look-something-up).

![/search with one match: the entry and Show in channel](images/search-result.png)

## Your IDs

`/link` shows your Discord ID, the channel's ID and which character you're linked to.

## What you see

Your roll is posted in the channel with the dice, the total and anything the dice decide on their own: natural 20s, Draw Steel tiers, Hope/Fear, 5e crits, death saves. **Anything that needs a DC stays private.** The GM gets the outcome in a DM and can **reveal** it in the thread.

Every card's footer says how old your character's stats are. If they're more than two weeks old, ask your GM to open Foundry.

## When the GM asks for a roll

A GM can run `/request`. You get a ping and a **Roll …** button; press it to roll. A group request pings the whole party, and each player presses once.

## Attacks and damage

- Pick a **Target** on the attack, or the GM sets one for the thread with `/target`. The attack is then judged against the target's AC right away.
- **On a hit you're asked for damage automatically**, in the thread: "Roll damage" on a hit, "Roll critical damage" on a critical.
- In PF2e, if a situation changes the damage, you pick it from a menu: "Target off-guard: +1d6 Sneak Attack", "Hunted prey", "Personal Antithesis (+4)" and so on. If the target is already off-guard, it's picked for you.
- Critical specialization effects appear on critical damage cards (PF2e).

![An attack against a target, followed by the automatic damage request](images/strike-hit.png)


## Spell saves

Cast a spell with a save (e.g. Fireball). The card rolls the damage and asks **"Who's in the area?"**. Pick every creature in the area (the thread target is pre-selected) and the bot rolls each one's save against your spell DC. You see that the saves were rolled; the GM sees each result and applies the damage and conditions.

![Fireball card with the "Who's in the area?" menu](images/spell-save-menu.png)


## Skill actions (PF2e/SF2e)

Trip, Grapple, Shove, Reposition, Disarm, Demoralize, Feint, Tumble Through, Create a Diversion, Steal, Escape, Make an Impression and Bon Mot (if you have the feat) are listed under **Skill Action**. The Athletics actions and Escape have MAP variants under **Options**. Add a **Target** and they're judged against the creature's Reflex, Fortitude, Will, Perception or Athletics DC.

## Rerolls

Under a check or attack you may see **Reroll (Hero Point)** in PF2e or **Reroll (Inspiration)** in 5e. Pressing it spends the point in Foundry and rolls again, and the new roll is the one that counts. A reroll can't be rerolled.

## Dying

- **PF2e:** while dying you get **Recovery Check (Dying N)**. It's judged publicly against DC 10 + dying, and your dying value is updated in Foundry.
- **5e:** roll **Death Saving Throw**. The success or failure is marked on your sheet. A natural 20 brings you back at 1 HP; a natural 1 counts as two failures.
