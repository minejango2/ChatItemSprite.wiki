# _WIP_

Unlike other ChatItem plugins, **ChatItemSprite supports displaying sprites on chat**. We are displaying sprites with [MiniMessage's `<sprite>` tag](https://docs.papermc.io/adventure/minimessage/format/#sprite), and this page will describe "how to use `<sprite>` MiniMessage tags."

## `define-sprites` Format
Our `define-sprites` is just a `String`, which you'll put `<sprite>` on almost every situations. Additionaly, you can dye your display sprite with <color> MiniMessage tags if you want. ("<green><sprite:blocks:block/white_wool>" etc.)

### `<sprite>`
The basic format of `<sprite>` tag is `<sprite[:atlas]:sprite>`.

To put it simply, [`atlas`](https://minecraft.wiki/w/Atlas) is the category of sprite. In most situations, you'll use `minecraft:blocks` and `minecraft:items`. For special items, (block entities like decorated pot, chests, shulker boxes etc.) they maybe could use their own atlases like `minecraft:decorated_pots`, `minecraft:chests` and `minecraft:shulker_boxes`. You need to search for those special items' atlas (for example, you can check on game file: `asstes/minecraft/atlas` in version jar. (which is on `%appdata%\.minecraft\versions`))

`sprite` is almost like just a texture path on `assets/minecraft/textures`. For example, diamond block's texture is stored in `assets/minecraft/textures/block/diamond_block.png`, which `sprite` component is `minecraft:block/diamond_block`. So the format of diamond block's `<sprite>` tag is `<sprite:"minecraft:blocks":"minecraft:block/diamond_block">`.

### Custom Item
Each Custom item plugin has a slightly different method for saving sprites.


## internal item resolves
_(check [BlockResolver.java](https://github.com/minejango2/ChatItemSprite/blob/main/src/main/java/minej/minejango2/chatitemsprite/renderer/BlockResolver.java) for raw/recent update)_
Some items sprites are not simple; Some of them are using other block's sprite (like carpet), or using multiple sprites (like crafting table) etc. So ChatItemSprite internally define their display sprites.

### + `_top`
* Logs, Stems
* Stripped Logs, Stripped Stems
* `anvil`
* `barrel`
* `big_dripleaf`
* `cartography_table`
* `chipped_anvil`
* `damaged_anvil`
* `daylight_detector`
* `glass`
* `honey_block`
* `jigsaw`
* `jukebox`
* `lilac`
* `peony`
* `rose_bush`
* `scaffolding`
* `small_dripleaf`
* `sticky_piston`

### + `_side`
* Nyliums
* `ancient_debris`
* `basalt`
* `composter`
* `dirt_path`
* `enchanting_table`
* `end_portal_frame`
* `flowering_azalea`
* `grass_block`
* `lodestone`
* `mycelium`
* `piston`
* `podzol`
* `polished_basalt`
* `purpur_pillar`
* `quartz_pillar`
* `reinforced_deepslate`
* `sculk_catalyst`
* `sculk_sensor`
* `sculk_shrieker`
* `stonecutter`
* `target`

### + `_front`
* `bee_nest`
* `beehive`
* `blast_furnace`
* `crafting_table`
* `fletching_table`
* `furnace`
* `loom`
* `observer`
* `smithing_table`
* `smoker`
* `sunflower`

### + `_plant`
* `azalea`
* `twisting_vines`
* `weeping_vines`

### other custom defines
| material | string |
| -------- | ------ |
| `calibrated_sculk_sensor` | `"<sprite:blocks:block/calibrated_sculk_sensor_input_side>"` |
| `chain_command_block` | `"<sprite:blocks:block/chain_command_block_back>"` |
| `chiseled_bookshelf` | `"<sprite:blocks:block/chiseled_bookshelf_empty>"` |
| `command_block` | `"<sprite:blocks:block/command_block_back>"` |
| `conduit` | `"<sprite:blocks:entity/conduit/break_particle>"` |
| `crafter` | `"<sprite:blocks:block/crafter_north>"` |
| `decorated_pot` | `"<sprite:decorated_pot:entity/decorated_pot/decorated_pot_side>"` |
| `dried_ghast` | `"<sprite:blocks:block/dried_ghast_hydration_0_north>"` |
| `grindstone` | `"<sprite:blocks:block/grindstone_round>"` |
| `lectern` | `"<sprite:blocks:block/lectern_base>"` |
| `moss_carpet` | `"<sprite:blocks:block/moss_block>"` |
| `repeating_command_block` | `"<sprite:blocks:block/repeating_command_block_back>"` |
| `respawn_anchor` | `"<sprite:blocks:block/respawn_anchor_side0>"` |
| `snow_block` | `"<sprite:blocks:block/snow>"` |
| `sticky_piston` | `"<sprite:blocks:block/piston_top_sticky>"` |
| `suspicious_gravel` | `"<sprite:blocks:block/suspicious_gravel_0>"` |
| `suspicious_sand` | `"<sprite:blocks:block/suspicious_sand_0>"` |
| `trial_spawner` | `"<sprite:blocks:block/trial_spawner_side_inactive>"` |
| `vault` | `"<sprite:blocks:block/vault_front_off>"` |


### block that using `minecraft:items` atlas' sprites
* `bamboo`
* `barrier`
* `bell`
* `brewing_stand`
* `cake`
* `campfire`
* `candle`
* `cauldron`
* `comparator`
* `flower_pot`
* `hopper`
* `iron_chain`
* `iron_door`
* `kelp`
* `lantern`
* `leaf_litter`
* `nether_wart`
* `pink_petals`
* `pitcher_plant`
* `pointed_dripstone`
* `repeater`
* `resin_clump`
* `sea_pickle`
* `sniffer_egg`
* `soul_campfire`
* `soul_lantern`
* `structure_void`
* `sugar_cane`
* `sulfur_spike`
* `turtle_egg`
* `wheat`
* `wildflowers`

### other custom defines

### color
