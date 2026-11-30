# D&D 5e

Built for the dnd5e system (v6). It's tested against sample data so far, not yet against a live world.

## What syncs

- Ability checks and saves, skills, tools, initiative
- **Attacks** from item activities, with to-hit and damage (critical damage doubles the dice)
- **Save activities**, from spells and features alike (Fireball, Breath Weapon), with save ability, DC, damage and what happens on a success
- Death saving throws, hit dice, spell save DC
- AC, Heroic Inspiration, death save marks
- Creatures on the active scene: AC and all their rolls

## Checks

d20 rolls with **advantage/disadvantage** under **Options** in the `/roll` form. The GM sets the DC (Set DC, `/request`, or the **DC** box in the `/roll` form), and the outcome is Success or Failure. Attacks are **Hit / Miss**, and a natural 20 is a **critical hit**.

Advantage from conditions isn't detected; players pick it under **Options** themselves.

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

- Grapple/shove as save-based actions
- Applying conditions from spells
- Concentration tracking
