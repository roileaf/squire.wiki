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

**`/target`** opens a pop-up where you pick the creature that attacks in this thread (or channel) are against. Tick **Off-guard** for flanking or a hidden attacker, which can't be detected. Pick **No target** to remove it. A player's own **Target** on a roll overrides the thread target.

Targets come from the **active scene** in Foundry. When a creature isn't listed, open its scene so it syncs.

## The battle map

**`/map`** shows the active scene, so a fight can go on between sessions. Every map is private: each player sees their own, and yours shows every token, real names, no fog. Its **Token to move** menu lists every token by its real name (a creature whose name is hidden from players says so, e.g. *players see "Creature"*). Pick one, then move it with the arrows or **Go to…**. Players only ever see the names they may see. Players move only the tokens they own in Foundry: their character, plus any familiar or companion you give them ownership of. **Undo** takes back anyone's move for you. Moves reach Foundry when you open the world; until then the bot's map is the one that counts, and a fresh sync from Foundry keeps the Discord moves.

![The GM's /map: every token by its real name and the Token to move menu](images/map-gm.png)

**Switching scenes:** **Switch scene** (the menu under your map, when more than one scene is shared) lists the active scene and every scene in Foundry's navigation bar. Pick one and `/map` shows it to everyone from then on (players press 🔄 or open `/map` again); Foundry makes it the active scene when you next open the world. To offer a scene for switching, put it in the navigation bar in Foundry (and open the world once so it uploads). Activating a scene in Foundry switches `/map` too.

What players see is what Foundry shows them: hidden tokens and hidden tiles aren't sent, and a creature's name appears only if its token shows the name on hover or always (otherwise "Creature"). A token with the **Secret** disposition gets a grey ring, so its attitude doesn't show.

**Vision and fog.** With **Token Vision** on in the scene's settings, each player's `/map` shows what their own tokens see, as in Foundry, worked out by the bot from Foundry's sight walls, doors, lights, darkness and Global Illumination, and each token's vision range (darkvision), vision cone, carried light and hearing. Lights are drawn with their radius, cone and colour; darkness sources put them out. Out of sight is black; with fog exploration on, explored areas stay dimmed. They're shared by the party: they start from your linked players' fog in Foundry and grow with what each player's tokens see in Discord. Creatures heard but not seen show as a dashed outline with no name or picture. Creatures and other party members out of a player's sight aren't drawn on their map and don't steer their **Go to…** paths. Not simulated: each player's own explored area (the party shares one), detection modes other than hearing, conditions such as Invisible, and levels. Without Token Vision the whole map area is visible to players, so only switch to such a scene when the party may see it. Players never see the scene list's other maps unless you switch to them. To share nothing, turn off **Share scenes with Discord**.

## Rolling as a PC or a creature

- In the `/roll` form, **Who rolls?** has two menus: **A character** (your own PC first, then the other PCs) and **A creature on the scene**. Each holds 25; if the scene has more creatures, the form says only the first 25 fit.

![The GM's Who rolls? step: a character menu and a creature menu](images/roll-gm-who.png)

- **A PC** rolls as any synced PC, such as Valeros. Without a PC of your own, the roll list shows that PC's rolls.
- **A creature** rolls as a creature on the active scene, such as a Goblin using Dogslicer against Valeros (pick Valeros in the **Target** menu).
  - Attacks are judged against the PC's AC, and you get **Roll damage** and then **Apply** to the PC.
  - Saves against a PC use that PC's spell or class DC.
  - Save spells cast by a creature offer the PCs in the area menu.
  - Creature rolls are **secret by default**; turn **Secret** off in the form to show them.
- The **DC** box (in the **Modifier…** pop-up of the `/roll` form) judges any of your rolls against that DC immediately.

## Hero Points and Inspiration

**`/hero`** opens a pop-up: pick the character, then how many to give. It gives a Hero Point (PF2e) or Heroic Inspiration (5e). You can give more (PF2e), or take one away. It never goes above the maximum or below 0.

## Initiative

An **Initiative** roll, or any roll with **Initiative** ticked in the **Modifier…** pop-up, is set on that character's combatant in Foundry's **active encounter**. The DM confirms, or says "no active encounter" or "not part of the active encounter".

## What players never see

Players see the dice and anything the dice decide on their own. **DCs and degrees of success stay in your DM** unless you reveal them; a reveal shows the outcome, never the DC. Secret rolls show the player only "🤫 Rolled secretly".
