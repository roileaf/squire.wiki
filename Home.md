# Squire

**Squire** (formerly Discord Roller) lets your players roll their Foundry VTT characters from Discord: between sessions, with Foundry closed and no GM online. They use their real modifiers, and every roll is posted back into Foundry chat the next time a GM opens the world.

It has two parts:


- **A Foundry module.** When a GM has a world open, it sends a snapshot of each linked character's rolls to the bot. It also carries out what the GM approves from Discord: applying damage, conditions, initiative and so on.
- **A small Discord bot.** You host it. Players roll with slash commands, and GMs get a private DM for every roll.

Supported systems: **Pathfinder 2e, Starfinder 2e, D&D 5e, Draw Steel, Daggerheart**. One bot can serve several campaigns at once, each linked to its own Discord channels.

![GM DM for a Fireball: each creature's save, damage share and Apply to all](images/spell-save-gm.png)

*Screenshots on this wiki are rendered from the bot's real output, using sample characters.*

## Start here

1. [Installation](Installation): install the module and get the bot.
2. [Bot Setup](Bot-Setup): create the Discord application and run the bot. On **The Forge** or other cloud hosting, see [Hosting](Hosting).
3. [Foundry Setup](Foundry-Setup): connect a world, choose its channels, link players to characters.

## Using it

- [Player Guide](Player-Guide): `/roll`, damage, targets, rerolls, spell saves.
- [GM Guide](GM-Guide): DCs, reveals, requests, rolling as creatures, applying results in Foundry.
- [Commands](Commands): every command and what its form does.
- [The battle map](Commands#map-the-battle-map): `/map` shows the active scene privately; move your token from Discord, around walls and doors.
- [Looking things up](Commands#search-look-something-up): `/search` for spells, feats, conditions and rules.
- [Live Assistant](Live-Assistant): a GM-only window in Foundry that listens to the session voice channel and helps with rules, NPCs and recaps.

## Game systems

- [Pathfinder 2e and Starfinder 2e](Pathfinder-2e)
- [Kingdom Turn](Kingdom-Turn): `/kingdom` for Kingmaker kingdom management
- [D&D 5e](DnD-5e)
- [Draw Steel](Draw-Steel)
- [Daggerheart](Daggerheart)

## Reference

- [How It Works](How-It-Works): snapshots, the action queue, chat import.
- [Security](Security): read this before hosting the bot.
- [Troubleshooting](Troubleshooting)

## Status

**Current release: 1.1.x.** PF2e has been played live. SF2e, D&D 5e, Draw Steel and Daggerheart have only been tested against sample data so far. Please [report issues](https://github.com/roileaf/squire/issues).
