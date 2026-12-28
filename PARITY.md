# Parity with upstream

Upstream: https://github.com/af-an/simpleluckyblock, commit `99896046586288b767f5746f7ea13e34fcca730c`, folder `FABRIC`. The Modrinth file for 1.21.11 has the same version number 1.0.0; the repository is followed.

| Upstream | Here |
|---|---|
| `simple_lucky_block:lucky_block`, strength 0.2, grass sound, pushable | same |
| No loot table: breaking it gives only the outcome | same |
| Recipe, recipe advancement, own creative tab | same |
| Outcome only when a player breaks it, creative too | same |
| 20 % bad (5 outcomes), 65 % normal (25), 15 % great (13), with their items and counts | same |
| Sounds, particles, explosion of power 2.5, 20 experience orbs of 5 to 14 | same |
| `block_drops` game rule stops the item drops | same |
| Blank enchanted books, 2 to 4 or 1 to 2 in one stack | same number, one by one, each enchanted |
| Falling block 3 above, replacing what is there | highest free space up to 3 above |
| 1 in 150 chunks, on the surface block, in overworld biomes without oceans, rivers, mushroom fields | same for Minecraft's biomes; biomes of other mods are not included (add them to the tag `simple_lucky_block:has_lucky_block`) |

## Better than the original

| Change | Proof |
|---|---|
| A falling block never deletes a block above | test `a falling block never takes the place of a block above` |
| Enchanted books are enchanted | test `enchanted books drop one by one, each enchanted` |
