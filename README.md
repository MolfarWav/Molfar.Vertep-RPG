# Molfar Vertep: RPG

An optional app for [Molfar Vertep](https://github.com/MolfarWav/Molfar.Vertep), a companion to Roleplay: character sheets with
levels, turn-based combat, a muster (backpack and belt) and a hand-over to and from a Roleplay chat. Roleplay
works fully without it.

Hand-over with Roleplay: `docs/contract/README.md`.

Status: a test version. Built and tested: the rules library (`src/rules/`), the Party, Muster and Battle screens, and the hand-over with Roleplay (a fight from a chat, played here, its result back in the chat; contract 0.1). Not built yet: loot into the backpack, XP for a fight, injuries into Roleplay's Dashboard, sheets made from a card by a model, undoing a result when its message is swiped or deleted. Needs Roleplay with the Fight button and an engine whose `openApp` carries a view name (1.21.1 or newer); both apps must be installed from the MolfarWav repositories, and this one under the id `rpg` (the Store does that).

- Run the screens: `bun run preview`, then open `http://localhost:4175/?screen=party` (a design preview on example data; add `&theme=light`, `&lang=uk`, `&skin=cyberpunk`).
- Rules: five stats (`might`, `agility`, `endurance`, `wits`, `spirit`), levels 1 to 10 with XP and free points, HP from
  endurance and level, five strike zones with two guard points, injuries that last after the fight, a four-step defeat ladder.
- Code judges, a model only proposes: every number from a model or a user goes through `cleanSheet`.
- Checks: `bun run typecheck`, `bun test`, `bun run sim -- --n 10000 --a fixtures/party4.json --b fixtures/goblins2.json`.
- Balance report: `docs/BALANCE.md`.

This is a separate app of the Molfar Vertep family; licensed AGPL-3.0, see `LICENSE`.
