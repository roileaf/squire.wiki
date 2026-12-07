# Commands

Most commands have no options: type the name and press Enter. (`/assistant` takes a subcommand.) Most open a **form**, a message only you see, with menus and buttons. `/r`, `/search`, `/target` and `/hero` open a **pop-up** instead.

## `/roll`: anything your character can roll

| Part | Who | What it does |
|---|---|---|
| **Who rolls?** | GM | Two menus: **A character** (a PC) or **A creature on the scene** (secret by default), up to 25 each. **Change roller** brings them back. |
| **Kind of roll** | everyone | Skill, Skill Action, Save, Perception, Attack… The list below shows that kind. **⭐ Recent** (first, once you have rolled) lists your last 5 rolls with this character. |
| **Roll** | everyone | The roll itself. |
| **Options** | everyone | Only when the roll has them: attack variants (MAP 2 / MAP 3, "MAP 2 vs prey"), advantage/disadvantage, edge/bane/double edge/double bane. |
| **Target** | everyone | Only for attacks, skill actions, spell attacks and healing/damage rolls: attacks use the creature's AC, skill actions its DC (Demoralize: Will). Healing and creature rolls can target PCs. Without one, the thread's target applies. |
| **Modifier…** | everyone | A pop-up: situational bonus/penalty (−20 to +20), **Initiative** (use the roll as initiative in the combat tracker), and for GMs a **DC** to judge the roll against. |
| **Secret** | everyone | Only the GM sees the result. |
| **Roll** button | everyone | Posts the roll in the channel and closes the form. |

## `/r`: free dice

A pop-up: the **dice formula** (`2d6+3`, `4d6kh3`, `1d20+5`) and **who sees the result** (everyone, or only the GM).

## `/request`: GM asks for a roll

`/request` has no options. It opens a form that only you see:

| Part | What it does |
|---|---|
| **Who rolls?** | A player, or **Everyone here** (the players in this thread or channel). **Show all players…** lists the rest. |
| **Kind of roll** | Skill, Skill Action, Save, Perception, Attack… The roll list below shows that kind. |
| **Rolls** | Up to four, picked across kinds (one attack at most). |
| **Target** | A creature on the active scene. Attacks use its AC and skill actions its DC; the form shows the number. |
| **Set DCs** | A hidden DC for each roll the target doesn't cover (AC for an attack without a target). Daggerheart asks for a **Difficulty**, Draw Steel tests for **easy, medium or hard**; the button then reads **Set difficulty**. Draw Steel abilities have nothing to set. |
| **Pick one** | With several rolls: the player rolls only one. Off: they roll each. |
| **Secret** | Hide the results from players. |
| **Send** | Posts the request: a button per roll. The outcome goes to your DM. |

## `/target`: GM sets the thread's target

A pop-up: a creature on the active scene (or **No target** to clear it), and **Off-guard** (flanked, can't see the attacker…).

## `/hero`: GM gives Hero Points / Inspiration

A pop-up: the character, and how many to give (1–3) or take away.

## `/map`: the battle map

Shows the active scene, privately: only you see your map. A player's map shows what their own tokens see; the GM's shows every token by its real name. The map with a lettered and numbered grid and the tokens (green ring friendly, red hostile, yellow neutral; the token being moved has a white ring and its path this turn is drawn in gold). Under it:

![A player's private /map after moving through a doorway: path drawn in gold, Speed used this turn](images/map-player.png)

![The GM's /map: every token by its real name and the Token to move menu](images/map-gm.png)

| Control | Who | What it does |
|---|---|---|
| ↖ ⬆ ↗ ⬅ ➡ ↙ ⬇ ↘ | everyone | Move one square. Walls, closed doors, the map edge and other creatures stop you, and say why (only to you). |
| **📍 Go to…** | everyone | Type a square, e.g. `F7`. The bot finds the shortest way around walls and enemies (allies can be passed through) and moves you there. |
| **↩️ Undo** | everyone | Take back your last move (the GM can take back anyone's). |
| **🔍 Whole map / Close up** | everyone | Big maps open close up around your token; switch to the whole map and back. |
| **🔄** | everyone | Redraw with the latest positions. |
| **Your token** menu | players with several tokens | The tokens you own in Foundry (your character, a familiar, a companion); pick which one the arrows move. |
| **Token to move** menu | GM | Every token by its real name. |
| **Switch scene** menu | GM | The active scene and those in Foundry's navigation bar, when there's more than one; Foundry activates the pick when the GM opens the world. |

Distances use the scene's diagonal rule (PF2e: 5, 10, 5…). The card adds up this turn's movement and says what it costs and what's left, in the system's terms:

| System | Example |
|---|---|
| PF2e, SF2e | This turn: 30 ft = 2 Strides (2 actions), 20 ft left in this Stride. |
| D&D 5e | This turn: 45 ft: needs the Dash action, 15 ft left. |
| Draw Steel | This turn: 7 squares: move action + main action, 3 left. |
| Daggerheart | This turn: 4 squares, within Close range (part of an action), 2 left. Beyond Close range (6 squares): may need an Agility Roll. |
| Others | This turn: 20 ft of 30 ft Speed, 10 ft left. |

The count starts again when another token moves. Speed comes from the character sheet (PF2e, SF2e, D&D 5e, Draw Steel).

**Vision.** When the scene has Token Vision on in Foundry, your map shows what your tokens see, like your view in Foundry: what's in line of sight of them and lit (daylight, a lamp, a torch, or within darkvision), drawn like Foundry: lights glow in their colour and stop at walls. Other places are black, or dimmed where explored. Creatures out of sight aren't drawn; one you only hear shows as a dashed outline with no name. Unseen creatures don't steer **Go to…**: if your path runs into one, you stop next to it ("something you couldn't see is in the way").

Moves reach Foundry when the GM opens the world. Square grids only.

## `/search`: look something up

A pop-up: type a name or a few words (`fireball`, `grab`, `frightened`). Only you see the reply:

| Matches | What you get |
|---|---|
| one | The entry itself. |
| several | A menu of up to 25, best first, each with its kind and compendium ("Spell 3 · Spells"). Pick one to read it; the menu stays, so you can read another. |
| none | "Nothing matches", try fewer or different words. |

![/search with several matches: a private menu to pick from](images/search-menu.png)

![/search with one match: the entry and Show in channel](images/search-result.png)

An entry shows its level, traits, details (cast, range, area, defense, price, bulk, prerequisites…), the full text and its source book. **Show in channel** posts it for everyone, with your name.

It searches the compendiums the GM chose (see [Foundry Setup](Foundry-Setup#searchable-compendiums)) and works with Foundry closed. Names count most, then traits, then the text.

## `/link`

Shows your Discord ID, this channel's ID and your linked character in this campaign. Only you see the reply.

## `/assistant`: opt out of the live assistant

Only exists when the bot runs with `ASSISTANT=on` (see [Live Assistant](Live-Assistant)). Only you see the replies.

| Subcommand | What it does |
|---|---|
| `/assistant optout` | The bot stops transcribing your voice and deletes your lines it already has. |
| `/assistant optin` | Lets it transcribe you again. |

## `/kingdom`: Kingmaker kingdom turn (PF2e)

See [Kingdom Turn](Kingdom-Turn).

`/kingdom` opens a menu that only you see:

| Button | Who | What it does |
|---|---|---|
| **Status** | anyone in a linked channel | The kingdom's level, Control DC, Unrest, Fame, resources, commodities, consumption and ruin, and what Discord doesn't apply. |
| **Activity check** | linked players, GM | Pick the phase, the activity, the kingdom skill and, for negotiations, the group. **Leader / modifier…** sets the leader rolling (default: the role your character holds) and a modifier (−20 to +20). **Secret**, then **Roll**. |
| **Event check** | linked players, GM | Pick this turn's event or an ongoing event, and a skill its stage allows. Leader, modifier and Secret as above. |
| **Turn tracker** | anyone in a linked channel | Repost the turn tracker. |
| **Collect** | GM | Roll the resource dice and collect lumber, luxuries, ore and stone from worksites. |
| **Upkeep** | GM | Add the Unrest increase and pay consumption. |
| **Event** | GM | Roll the kingdom event check. |
| **End turn** | GM | End the kingdom turn. |
