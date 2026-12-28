# Simple Lucky Block (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Simple Lucky Block in the game](./docs/cover.webp)

![broken](./docs/broken.webp)
<!-- /pictures -->

Unofficial Marrow port of [simpleluckyblock](https://github.com/af-an/simpleluckyblock) by af-an, for Minecraft `26.4.1` and Marrow `0.3.16`.

Not made by, endorsed by, or affiliated with af-an or Mojang Studios.

## What this mod does

Break a lucky block and something happens: 20 times in 100 something bad, 65 times something normal, 15 times something great. There are 43 outcomes, from a heap of dirt or an explosion to tool sets, falling ore blocks, spawn eggs, diamond armor, treasure and an experience shower. Lucky blocks generate on the surface of the overworld, outside oceans, rivers and mushroom fields. Craft one from eight gold ingots around a dispenser. The mod has its own creative tab.

As in the original, only a player breaking the block sets it off, creative players too. A block destroyed by an explosion or a command is just gone.

## Install

In the Marrow launcher, or `marrow add simpleluckyblock`.

## Status

Its in-game test, [`tests/e2e/simpleluckyblock.json`](./tests/e2e/simpleluckyblock.json), passes in the real Minecraft 26.4.1.

Tested in `SimHost`, `check --strict-wiring`, `pack`, a full compile and a short fuzz. Tried in a running 26.4.1 game on Windows: placing and breaking lucky blocks, the generation feature (through `/place feature`) and the look. Generation in new chunks and each single outcome were not checked in the game.

## Better than the original

- **Nothing above the block is deleted.** For a falling block upstream calls `FallingBlockEntity.spawnFromBlock` three blocks up (`LuckyBlock.java`, `createFallingBlock`), which removes whatever is there, a chest or bedrock included. Here the block starts in the highest free space up to three blocks up.
- **Enchanted books have an enchantment.** Upstream drops books without any. Each book here has what an enchanting table could give at level 30.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
