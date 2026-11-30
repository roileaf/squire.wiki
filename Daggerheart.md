# Daggerheart

Tested against sample data so far.

## What syncs

- **Traits** (Agility, Strength, …) and trait + **Experience** combinations
- **Attacks** with damage
- **Spellcast** trait
- **Reaction rolls** for each trait

## Duality rolls

Rolls are **Hope d12 + Fear d12 + modifier**:

- The card shows **"with Hope"** or **"with Fear"**, whichever die is higher, publicly.
- **Doubles** are a **Critical Success**.
- **Advantage** adds a d6, and **disadvantage** subtracts one.
- **Reaction rolls** don't generate Hope or Fear, so they show only the total.

## Difficulty

The GM sets the **Difficulty** (Set Difficulty in the DM, or **Set difficulty** in the `/request` form). The DM then shows *Success with Hope*, *Failure with Fear* and so on; reveal it when you want.

## Damage

An attack's damage uses its dice. **Critical damage** adds the dice's maximum to the roll: for 2d8+3 that's 16 + 2d8+3.

## Not supported (yet)

Targets, applying damage, Hope/Fear tracking and initiative are PF2e/5e only for now.
