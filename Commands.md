# Commands

## `/roll`: anything your character can roll

| Option | Who | Description |
|---|---|---|
| `what` (required) | everyone | The roll, picked from autocomplete. |
| `mode` | everyone | Advantage/disadvantage, edge/bane/double edge/double bane. Only options that fit the roll are offered. |
| `variant` | everyone | Attack variant, e.g. MAP 2 / MAP 3, or "MAP 2 vs prey" for a Flurry ranger. |
| `modifier` | everyone | Situational bonus/penalty, −20 to +20. |
| `secret` | everyone | Only the GM sees the result. |
| `target` | everyone | Creature on the active scene you attack or use a skill action on: attacks use its AC, skill actions its DC (Demoralize: Will). Healing and creature rolls can target PCs (`pc:…`). |
| `initiative` | everyone | Use this roll as initiative in the combat tracker. |
| `pc` | GM | Roll as this PC. |
| `npc` | GM | Roll as a creature on the active scene. Secret by default. |
| `dc` | GM | Judge the roll against this DC. |

## `/r`: free dice

| Option | Description |
|---|---|
| `formula` (required) | e.g. `2d6+3`, `4d6kh3`, `1d20+5`. |
| `secret` | Only the GM sees the result. |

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

| Option | Description |
|---|---|
| `target` (required) | A creature on the active scene, or `clear`. |
| `offguard` | Treat it as off-guard (flanked, can't see the attacker…). |

## `/hero`: GM gives Hero Points / Inspiration

| Option | Description |
|---|---|
| `player` (required) | Who gets it. |
| `amount` | Default 1. Use a negative number to take points away (−3 to 3). |

## `/link`

Shows your Discord ID, this channel's ID and your linked character in this campaign. Only you see the reply.

## `/kingdom`: Kingmaker kingdom turn (PF2e)

See [Kingdom Turn](Kingdom-Turn).

| Subcommand | Who | Description |
|---|---|---|
| `status` | anyone in a linked channel | The kingdom's level, Control DC, Unrest, Fame, resources, commodities, consumption and ruin, and what Discord doesn't apply. |
| `roll` | linked players, GM | Roll a kingdom activity: `activity` and `skill` (required), `group`, `modifier` (−20 to +20), `secret`. |
| `eventroll` | linked players, GM | Roll a check against this turn's event or an ongoing event: `event` and `skill` (required), `leader`, `modifier` (−20 to +20), `secret`. |
| `collect` | GM | Roll the resource dice and collect lumber, luxuries, ore and stone from worksites. |
| `upkeep` | GM | Add the Unrest increase and pay consumption. |
| `event` | GM | Roll the kingdom event check. |
| `turn` | anyone in a linked channel | Repost the turn tracker. |
| `endturn` | GM | End the kingdom turn. |
