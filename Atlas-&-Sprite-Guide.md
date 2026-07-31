Unlike other ChatItem plugins, **ChatItemSprite supports displaying sprites on chat**. We are displaying sprites with [MiniMessage's `<sprite>` tag](https://docs.papermc.io/adventure/minimessage/format/#sprite), and this page will describe "how to use `<sprite>` MiniMessage tags."

## `define-sprites` Format
Our `define-sprites` is just a `String`, which you'll put `<sprite>` on almost every situations. Additionaly, you can dye your display sprite with <color> MiniMessage tags if you want. ("<green><sprite:blocks:block/white_wool>" etc.)

### `<sprite>`
The basic format of `<sprite>` tag is `<sprite[:atlas]:sprite>`.

To put it simply, [`atlas`](https://minecraft.wiki/w/Atlas) is the category of sprite. In most situations, you'll use `minecraft:blocks` and `minecraft:items`. For special items, (block entities like decorated pot, chests, shulker boxes etc.) they maybe could use their own atlases like `minecraft:decorated_pots`, `minecraft:chests` and `minecraft:shulker_boxes`. You need to search for those special items' atlas (for example, you can check on game file: `asstes/minecraft/atlas` in version jar. (which is on `%appdata%\.minecraft\versions`))

`sprite` is almost like just a texture path on `assets/minecraft/textures`. For example, diamond block's texture is stored in `assets/minecraft/textures/block/diamond_block.png`, which `sprite` component is `minecraft:block/diamond_block`. So the format of diamond block's `<sprite>` tag is `<sprite:"minecraft:blocks":"minecraft:block/diamond_block">`.

### Custom Items
Custom items added via plugins are **not** detected as distinct item from vanilla, so ChatItemSprite has to proceed these items manully. Currently, ChatItemSprite supports 4 Custom Item Plugins. (ItemsAdder, Oraxen, Nexo, CraftEngine)

If you want to display your custom items with sprites on chat, you need to define your custom item's display sprite in `define-sprites`. the format is `"<plugin>:<item_id>": "<sprite> MiniMessage string"`. For example, if you want to define ItemsAdder's `custom_sword` in `custom_pack`, you have to add `"itemsadder:custom_pack:custom_sword": "<sprite:items:"custom_pack:custom_sword">"`. Remember, custom pack is NOT an `atlas` name. 

Each Custom item plugin has a slightly different method for saving sprites:

### ItemsAdder
_note: ChatItemSprite has custom ItemsAdder fallback bringing `textures:` in ItemsAdder's item configs' `resources:`. If custom item is using custom models, (`.json`) ItemsAdder fallback is **not** able to bring it._
* `atlas`: blocks are stored in `minecraft:blocks`, items are stored in `minecraft:items` like vanilla
* `sprite`: every sprites are stored as their own path with pack name like `pack_name:custom/custom_item`, EXCEPT they stored in `\textures` directly (`resourcepack\textures\custom_item.png`); they need to moved in folders (like `resourcepack\textures\custom\custom_item.png`)

### Oraxen
* `atlas`: every blocks and items are stored in `minecraft:items`.
* `sprite`: every sprites are stored as their own path like `minecraft:default/amethyst_ore`.

### Nexo (LACK OF INFORMATION)
_I wasn't able to reach about Nexo's sprite store method, please made an issue on Github or contact me with minejango2@gmail.com for these informations_

### CraftEngine
* `atlas`: blocks are stored in `minecraft:blocks`, items are stored in `minecraft:items` like vanilla
* `sprite`: every sprites are stored as their own path like `minecraft:item/custom/drill_selected` (if you stored your sprites at `assets\pack_name`, the sprite format will be `pack_name:own/path/`)

----
## internal item resolves
_(check [BlockResolver.java](https://github.com/minejango2/ChatItemSprite/blob/main/src/main/java/minej/minejango2/chatitemsprite/renderer/BlockResolver.java) or [SpriteLookupResolver.java](https://github.com/minejango2/ChatItemSprite/blob/main/src/main/java/minej/minejango2/chatitemsprite/renderer/SpriteLookupResolver.java) for internal fix methods)_
Some items sprites are not simple; Some of them are using other block's sprite (like carpet), or using multiple sprites (like crafting table) etc. So ChatItemSprite internally define their display sprites. Additively, some blocks' prefix (`waxed_`, `infested_`) are automatically removed internally for convenience. 

All of this internal autofixes are **overridden by `define-sprites`**.

### "material + `_top`"
final string: `"<sprite:atlas:material_top>"`
* (Normal, Stripped) Logs (oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak), (Normal, Stripped) Nether Stems (crimson, warped)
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

### "material name + `_side`"
final string: `"<sprite:atlas:material_side>"`
* Nyliums (crimson, warped)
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

### "material name + `_front`"
final string: `"<sprite:atlas:material_front>"`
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

### "material name + `_back`"
final string: `"<sprite:atlas:material_back>"`
* Command Blocks (impulse, chain, repeat)

### "material name + `_plant`"
final string: `"<sprite:atlas:material_plant>"`
* `azalea`
* Nether vines (crimson, warped)

### using other item's sprite
* Carpets - Wools
* * Moss Carpets - Moss Blocks
* Glass Panes - Glasses
* (Normal, Stripped) Woods, Hyphaes - (Normal, Stripped) Logs, Stems
* `debug_stick` - `stick`
* `snow_block` - `snow` (they are different block)

### blocks that using `minecraft:items` atlas' sprites
* Doors (iron, oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, crimson, warped)
* Signs, Hanging Signs (iron, oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, crimson, warped)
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

### using colors at front
| material | color | note |
| -------- | ----- | ---- |
| `acacia_leaves` | `#48b518` | - |
| `birch_leaves` | `#80a755` | - |
| `bush` | `#7cbd6b` | - |
| `dark_oak_leaves` | `#48b518` | - |
| `fern` | `#7cbd6b` | - |
| `jungle_leaves` | `#48b518` | - |
| `large_fern` | `#7cbd6b` | add suffix `_top` |
| `lily_pad` | `#71c35c` | - |
| `mangrove_leaves` | `#92c648` | - |
| `oak_leaves` | `#48b518` | - |
| `short_grass` | `#7cbd6b` | - |
| `spruce_leaves` | `#619961` | - |
| `tall_grass` | `#7cbd6b` | add suffix `_top` |
| `vine` | `#48b518` | - |

### other custom defines
| material | string |
| -------- | ------ |
| `calibrated_sculk_sensor` | `"<sprite:blocks:block/calibrated_sculk_sensor_input_side>"` |
| `chiseled_bookshelf` | `"<sprite:blocks:block/chiseled_bookshelf_empty>"` |
| `clock` | `"<sprite:items:clock_00>"` |
| `compass` | `"<sprite:items:compass_16>"` |
| `conduit` | `"<sprite:blocks:entity/conduit/break_particle>"` |
| `crafter` | `"<sprite:blocks:block/crafter_north>"` |
| `decorated_pot` | `"<sprite:decorated_pot:entity/decorated_pot/decorated_pot_side>"` |
| `dried_ghast` | `"<sprite:blocks:block/dried_ghast_hydration_0_north>"` |
| `grindstone` | `"<sprite:blocks:block/grindstone_round>"` |
| `lectern` | `"<sprite:blocks:block/lectern_base>"` |
| `moss_carpet` | `"<sprite:blocks:block/moss_block>"` |
| `respawn_anchor` | `"<sprite:blocks:block/respawn_anchor_side0>"` |
| `sticky_piston` | `"<sprite:blocks:block/piston_top_sticky>"` |
| `suspicious_gravel` | `"<sprite:blocks:block/suspicious_gravel_0>"` |
| `suspicious_sand` | `"<sprite:blocks:block/suspicious_sand_0>"` |
| `trial_spawner` | `"<sprite:blocks:block/trial_spawner_side_inactive>"` |
| `vault` | `"<sprite:blocks:block/vault_front_off>"` |
