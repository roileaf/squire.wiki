# GM Guide

GMs are the Discord users listed in the bot's `GM_DISCORD_IDS`.

## The GM DM

Every roll is DM'd to each GM: public, secret and requested rolls alike. The DM shows the roll and links to the message. It updates in place as things happen, and carries buttons for what you can do next:

| Button | What it does |
|---|---|
| **Set DC** / **Set AC** | Enter the DC (AC for attacks, Difficulty in Daggerheart). The outcome appears in the DM only. |
| **Easy / Medium / Hard** | Draw Steel test difficulty. |
| **Reveal outcome** | Posts only the outcome in the thread, never the DC. |
| **Ask for damage** | Asks the player for damage. Usually not needed: hits ask for damage automatically. |
| **Roll damage** | For creature attacks you rolled, rolls the creature's damage. |
| **Apply / Half / Double** | Applies the damage to the target in Foundry, with resistances, weaknesses and immunities. |
| **Apply healing** | Heals the target in Foundry. |
| **Apply to all** | Applies a spell's damage to every creature, each with its share from its save. |
| **Apply conditions** | Applies each creature's conditions from a spell's saves. |
| **Apply Prone to Goblin** (and so on) | Applies a skill action's condition, on the target or, on a critical failure, on the roller. |
| **Reveal outcomes** | Posts each creature's save outcome for a spell. |

![GM DM waiting for a DC](images/check-gm-unset.png)

![GM DM for an attack judged against the target's AC](images/strike-gm-dm.png)

![GM DM for damage with Apply, Half and Double](images/damage-gm-apply.png)


Everything that changes Foundry is **queued**. The DM shows ⏳, and then ✅ once Foundry has applied it, within about 20 seconds while a GM has the world open. If it fails, the DM shows ⚠️ with the reason and the button comes back.

## Asking for rolls

- **`/request`** opens a private form. Pick a player (or **Everyone here**), up to four rolls, an optional target, then **Send**.
- With one player and a DC, the outcome is in your DM as soon as they roll, and a hit asks for damage right away.
- With everyone, each linked PC that has the roll is pinged. One summary DM fills in as they roll: "✅ Valeros — 22 · Success", "⏳ Ezren".
- **Set DCs** sets a hidden DC per roll (a Difficulty in Daggerheart, easy/medium/hard for Draw Steel tests); a target sets it for attacks and skill actions. **Secret** keeps the results from the players.

![Group request pinging the party](images/group-request.png)

![Group check summary DM filling in](images/group-summary.png)


You can press any player's buttons yourself if they're away.

## Targets

**`/target target:Goblin`** sets the creature that attacks in this thread (or channel) are against. Add `offguard:True` for flanking or a hidden attacker, which can't be detected. `target:clear` removes it. A player's own `target:` on a roll overrides the thread target.

Targets come from the **active scene** in Foundry. When a creature isn't listed, open its scene so it syncs.

## Rolling as a PC or a creature

- **`pc:`** rolls as any synced PC: `/roll pc:Valeros what:…`. Without a PC of your own, autocomplete for `what` lists every PC's rolls.
- **`npc:`** rolls as a creature on the active scene: `/roll npc:Goblin what:Dogslicer target:pc:Valeros`.
  - Attacks are judged against the PC's AC, and you get **Roll damage** and then **Apply** to the PC.
  - Saves against a PC use that PC's spell or class DC.
  - Save spells cast by a creature offer the PCs in the area menu.
  - Creature rolls are **secret by default**; use `secret:False` to show them.
- **`dc:`** judges any of your rolls against that DC immediately.

## Hero Points and Inspiration

**`/hero player:@x`** gives a Hero Point (PF2e) or Heroic Inspiration (5e). `amount:2` gives more (PF2e), and `amount:-1` takes one away. It never goes above the maximum or below 0.

## Initiative

An **Initiative** roll, or any roll with `initiative:True`, is set on that character's combatant in Foundry's **active encounter**. The DM confirms, or says "no active encounter" or "not part of the active encounter".

## What players never see

Players see the dice and anything the dice decide on their own. **DCs and degrees of success stay in your DM** unless you reveal them; a reveal shows the outcome, never the DC. Secret rolls show the player only "🤫 Rolled secretly".
