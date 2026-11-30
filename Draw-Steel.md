# Draw Steel

Tested against sample data so far.

## What syncs

- **Tests** for every characteristic, and for each characteristic + skill (a skill that applies adds +2)
- **Abilities** with their power roll bonus and tier effects

## Power rolls

Rolls are **2d10 + characteristic**:

| Total | Tier |
|---|---|
| 11 or less | Tier 1 |
| 12–16 | Tier 2 |
| 17 or more | Tier 3 |
| Natural 19–20 | Tier 3, critical |

Under **Options** in the `/roll` form:
- **Edge** gives +2 and **bane** −2.
- **Double edge** raises the tier by one and **double bane** lowers it by one.

## Abilities

The tier and the ability's effect for that tier are **public**, since the dice decide them, e.g. "Tier 2 — 6 damage; slowed (save ends)".

![Draw Steel ability with its tier and effect](images/draw-steel.png)


## Tests

Tests need a **difficulty**: pick **Easy / Medium / Hard** in the GM DM. Or set it up front: in the `/request` form, **Set difficulty** takes easy, medium or hard per test, and the test is judged as soon as it's rolled. The outcome stays in the DM until you reveal it:

| Difficulty | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Easy | Success with a consequence | Success | Success with a reward |
| Medium | Failure | Success with a consequence | Success |
| Hard | Failure with a consequence | Failure | Success |

A critical (natural 19–20) is always **Success with a reward**.

## Not supported (yet)

Targets, applying damage or conditions, and initiative are PF2e/5e only for now.
