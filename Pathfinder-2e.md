# Pathfinder 2e and Starfinder 2e

PF2e and SF2e share the same engine, so they share every feature below. PF2e has been played live; SF2e is untested so far.

## What syncs

- Perception, saves, every skill and lore
- **Strikes** with MAP variants (agile aware) and their damage, normal and critical
- Spell attacks and spell DCs per spellcasting entry, class DC
- **Spells with a save**, e.g. "Fireball (basic Reflex, DC 23)", with their damage and outcomes
- Damage-only spells, such as healing
- Initiative (Perception), flat checks (DC 5, DC 11)
- Hero Points, AC, the highest spell/class DC, dying
- **Skill actions**, derived from skills (see below)

## Checks

Checks use the four degrees of success, with natural 20/1 shifting the degree. The degree is decided against the DC from `/request`, Set DC, a target, or the **DC** box in the `/roll` form. Natural 20s and 1s are shown publicly; the outcome isn't.

## Strikes, targets and damage

- With a target, a Strike is judged against its AC, and **a Success asks for damage, a Critical Success for critical damage**, automatically.
- Off-guard is read from the creature's conditions (prone, grabbed…). Flanking and hidden attackers can't be detected: use `/target` and tick **Off-guard**.
- **Damage situations:** when a situation changes the damage, the player picks it. Each situation is read from the character's real rule elements:
  - *Target off-guard: +1d6 Sneak Attack* (also Precision edge and similar)
  - *Hunted prey* (Ranger), including **MAP 2/3 vs prey** variants for Flurry, and Masterful Hunter
  - *Personal Antithesis (+N)* for Thaumaturges with Exploit Vulnerability
  - *Hunted prey: critical specialization*, e.g. a knife's bleed
- **Critical specialization** notes appear on critical damage cards, with the condition they depend on, e.g. "(if the target is off-guard)".
- **Apply / Half / Double** applies damage in Foundry with weaknesses, resistances and immunities. The target's weaknesses are listed in the GM DM.

## Spell saves

1. The caster rolls the spell; the card rolls its damage at the spell's **base level** (no heightening).
2. **"Who's in the area?"**: the caster picks up to 25 creatures.
3. The bot rolls each creature's save against the spell DC.
4. The GM DM lists each result:
   - **Basic saves:** critical success none, success ½, failure full, critical failure double. **Apply to all** applies each share.
   - **Conditions** come from the spell's outcome text, e.g. Fear gives Frightened 1/2/3 and Fleeing. The four outcomes are shown once below the list, and **Apply conditions** sets them. "As failure, but…" outcomes inherit the failure's conditions.
5. **Reveal outcomes** posts each creature's outcome, never the DC.

![Fireball: basic Reflex saves with damage shares](images/spell-save-gm.png)

![Fear: conditions per creature and the spell's outcomes](images/fear-gm.png)


Condition durations aren't tracked ("paralyzed for 1 round" is applied as Paralyzed), so remove conditions when they end.

## Skill actions

| Action | Skill | vs | Critical Success | Success | Critical Failure |
|---|---|---|---|---|---|
| Demoralize | Intimidation | Will | Frightened 2 | Frightened 1 | — |
| Feint | Deception | Perception | Off-guard (until end of your next turn) | Off-guard (next melee attack) | You're off-guard |
| Trip | Athletics | Reflex | Prone + 1d6 bludgeoning | Prone | You fall prone |
| Grapple | Athletics | Fortitude | Restrained | Grabbed | It can grab you, or you fall prone |
| Shove | Athletics | Fortitude | Pushed up to 10 ft | Pushed 5 ft | You fall prone |
| Reposition | Athletics | Fortitude | Moved up to 10 ft | Moved 5 ft | It can move you 5 ft |
| Disarm | Athletics | Reflex | Drops the item | −2 with the item | You're off-guard |
| Tumble Through | Acrobatics | Reflex | Move through | Move through | Movement ends |
| Create a Diversion | Deception | Perception | Hidden from it, it's off-guard | Hidden from it, it's off-guard | — |
| Steal | Thievery | Perception | Item taken unnoticed | Item taken unnoticed | It notices |
| Escape | Athletics or Acrobatics | Athletics | Free + Stride 5 ft | Free | Can't try again this turn |
| Make an Impression | Diplomacy | Will | Attitude +2 steps | Attitude +1 step | Attitude −1 step |
| Bon Mot (feat) | Diplomacy | Will | −3 Perception and Will | −2 Perception and Will | You take −2 |

- The Athletics actions and Escape have the attack trait, so they get **MAP 2/3**.
- Bon Mot is listed only for characters with the feat.
- Pick the creature with the **Target** menu (in the `/roll` or `/request` form). Forgot? The GM DM has a **Against which creature?** menu that sets the DC from the creature you pick.
- The DC is 10 + the creature's save, Perception or Athletics modifier (Escape uses the grabber's Athletics DC; for an effect's escape DC, use Set DC). Without a synced defense, use Set DC.
- Conditions (Prone, Grabbed, Restrained, Frightened N, Off-Guard) get an **Apply** button. Frightened is raised, never lowered. Movement and item effects are shown as text.
- Disarm and Feint require training, which isn't checked.

![Trip judged against the creature's Reflex DC, with Apply Prone](images/trip-gm.png)


## Hero Points, initiative, dying

- **Reroll (Hero Point)** spends one in Foundry; `/hero` gives them out.
- Initiative goes to the active encounter.
- **Recovery checks** appear while dying, judged against DC 10 + dying; Foundry updates dying.

## Creatures

Every NPC on the active scene is synced with its own rolls, so GMs can pick them under **Who rolls?** in the `/roll` form. Creature Strikes are judged against PC AC, and creature saves against the PC's spell/class DC. They can also use skill actions against PCs and cast save spells at PCs.

## Limits

- Stats come from the last sync. Temporary buffs and conditions on the roller aren't included; use **Modifier…** in the `/roll` form.
- Heightened spells use base-level damage.
- Condition durations aren't tracked.

## Kingmaker kingdoms

With PF2e Kingmaker Tools active, you can run the kingdom turn from Discord. See [Kingdom Turn](Kingdom-Turn).
