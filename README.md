# mod-npc-gambler

Fork of [mod-npc-gambler](https://github.com/azerothcore/mod-npc-gambler) by the AzerothCore team, which adds an NPC who takes bets on a dice roll. This fork rewrites it with three games.

<!-- screenshot: The gambler's game menu (docs/mod-npc-gambler.png) -->

- Gamba: a 1 to 100 dice roll with a jackpot on 100.
- Rock-paper-scissors for one copper a win.
- Deathroll: player and NPC take turns rolling from 0 to the last roll, and whoever rolls 0 loses.
- A bet whose win would pass the gold cap is refused.

## Install

Clone into your AzerothCore source: `git clone https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-npc-gambler modules/mod-npc-gambler`, re-run CMake, and rebuild. Copy `conf/npc_gambler.conf.dist` to `npc_gambler.conf`. Spawn the NPC with `.npc add 601020`.

License: AGPL-3.0. Maintained for [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
