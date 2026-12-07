# D&D 5e

Built for the dnd5e system (v6). It's tested against sample data so far, not yet against a live world.

## What syncs

- Ability checks and saves, skills, tools, initiative
- **Attacks** from item activities, with to-hit and damage (critical damage doubles the dice)
- **Save activities**, from spells and features alike (Fireball, Breath Weapon), with save ability, DC, damage and what happens on a success
- Death saving throws, hit dice, spell save DC
- AC, Heroic Inspiration, death save marks
- Conditions on PCs and creatures, and the advantage dnd5e gives each roll
- Concentration save, and the grapple/shove DC (2024 rules)
- Creatures on the active scene: AC and all their rolls

## Checks

d20 rolls with **advantage/disadvantage** under **Options** in the `/roll` form. The GM sets the DC (Set DC, `/request`, or the **DC** box in the `/roll` form), and the outcome is Success or Failure. Attacks are **Hit / Miss**, and a natural 20 is a **critical hit**.

## Advantage from conditions

Advantage and disadvantage that conditions give are picked for you:

- **Checks, saves, skills and initiative** use what dnd5e itself works out from conditions and effects: Poisoned (disadvantage on checks), Restrained (Dex saves), Dodging (advantage on Dex saves), Invisible (initiative), War Caster (concentration), and so on.
- **Attacks** look at both sides. The attacker being Blinded, Frightened, Poisoned, Prone or Restrained gives disadvantage, and being Invisible gives advantage. A Blinded, Paralyzed, Petrified, Restrained, Stunned or Unconscious target gives advantage, and an Invisible one disadvantage. A Prone target gives advantage in melee and disadvantage at range.
- Advantage and disadvantage together cancel out.

The `/roll` form shows the pick under **Options** with the reason, e.g. "Disadvantage (Poisoned)", and the roll card says it too. You can still change it, or clear **Options** to roll normally. Saves the bot rolls itself (spell areas, requests) use it automatically.

Situations the bot can't see (a hidden attacker, a Frightened source out of sight, Help) are still picked by hand.

![5e critical hit against a target, with the critical damage request and Inspiration reroll](images/dnd5e-crit.png)


## Attacks and damage

- With a target, the attack is judged against its AC. A hit asks for damage automatically, and a crit asks for critical damage (doubled dice).
- **Apply / Half / Double** applies the damage through dnd5e's own damage handling, by damage type: resistance, immunity, vulnerability and temp HP all apply. **Apply healing** heals.

## Spell saves

"Fireball (Dex save, DC 15)" works like PF2e spell saves:

1. The caster rolls; the damage is rolled on the card.
2. **"Who's in the area?"**: pick the creatures.
3. Each creature rolls its save against the DC.
4. A **failed save takes full damage**. A successful save takes **half**, **none** or **full**, as the activity is set up (cantrips usually none).
5. **Apply to all** applies each creature's share in Foundry. **Reveal outcomes** posts Success/Failure per creature.

Conditions from 5e spells aren't applied automatically.

## Grapple and shove

With the 2024 rules, each character has **Grapple (DC X)**, **Shove: Prone (DC X)** and **Shove: Push 5 ft (DC X)** under **Action**. The DC is 8 + Strength modifier + proficiency bonus.

1. Roll it and pick the one creature you grab or shove.
2. The creature saves with **Strength or Dexterity**. The bot uses whichever is better, since that choice is the target's.
3. On a failure the GM gets **Apply conditions**, which applies **Grappled** or **Prone** in Foundry. A failed save against **Push** just says so; move the token yourself.

Worlds on the 2014 rules don't get these: there, grappling is an Athletics contest.

## Concentration

When damage is applied from Discord to a creature that is concentrating, it owes a concentration save. The DC is half the damage taken, at least 10 (and at most 30 with the 2024 rules).

- **A PC:** the player is pinged in the channel with a **Roll Concentration** button. It uses the character's concentration save, with War Caster's advantage. The result is posted: keeps concentrating, or loses concentration.
- **A creature:** the bot rolls its save at once and the GM sees the result in the damage card's DM.

A failed save ends concentration in Foundry. dnd5e's own chat prompt is skipped for damage applied from Discord, so nobody is asked twice. Damage applied in Foundry itself still gets dnd5e's normal prompt.

## Death saves

**Death Saving Throw** shows its result publicly, and the mark is made on the sheet in Foundry:
- 10 or higher: a success. The third success stabilizes and clears the marks.
- Below 10: a failure. A **natural 1** counts as two failures.
- A **natural 20** brings the character back at **1 HP** and clears the marks.

## Heroic Inspiration

**Reroll (Inspiration)** appears under checks and attacks while the PC has Inspiration, and spends it in Foundry. **`/hero`** gives Inspiration, or removes it.

## Creatures

A Goblin's Scimitar rolled from the `/roll` form with Brin in the **Target** menu is judged against Brin's AC, and a creature's save against a PC uses the PC's spell save DC. Creature save abilities (e.g. Breath Weapon) offer the PCs in the area menu.

## Not supported (yet)

- Applying conditions from spells
- Grapple and shove with the 2014 rules (Athletics contests)
