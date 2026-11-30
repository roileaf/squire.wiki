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

Run `/request` with no `what` to open a form that only you see: pick the player (or everyone), the kind of roll and up to four rolls, a target creature, **Pick one** and **Secret**. **Set DCs** gives each roll a hidden DC. **Send** posts the request. Or fill in the options below directly.

The player list shows who is in this thread or channel: players who rolled there, plus the thread's members (or who can see the channel). **Everyone here** asks only them; pick **Show all players…** for the rest.

| Option | Description |
|---|---|
| `what` | The roll. Leave it empty to open the form. |
| `what2`, `what3`, `what4` | More rolls. The player gets a button for each and rolls every one (in a group check, every one they have). |
| `pickone` | With several rolls: the player rolls only one of them (e.g. Escape with Athletics or Acrobatics). |
| `player` | Who should roll. |
| `everyone` | Ask every linked PC that has the roll, with one summary DM. |
| `dc` | Hidden DC / Difficulty for `what`, and for any roll without its own. The outcome goes straight to your DM. |
| `dc2`, `dc3`, `dc4` | Hidden DC for `what2`, `what3`, `what4`. |
| `target` | A creature on the active scene: attacks are judged against its AC, skill actions against its DC. Ignored when `dc` is set. |
| `secret` | Hide the results from players. |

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
