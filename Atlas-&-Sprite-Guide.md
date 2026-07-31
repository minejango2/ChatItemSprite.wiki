# _Work in process_

Unlike other ChatItem plugins, **ChatItemSprite supports displaying sprites on chat**. We are displaying sprites with [MiniMessage's `<sprite>` tag](https://docs.papermc.io/adventure/minimessage/format/#sprite), and this page will describe "how to use `<sprite>` MiniMessage tags."

## `define-sprites` Format
Our `define-sprites` is just a `String`, which you'll put `<sprite>` on almost every situations. Additionaly, you can dye your display sprite with <color> MiniMessage tags if you want. ("<green><sprite:blocks:block/white_wool>" etc.)

### `<sprite>`
The basic format of `<sprite>` tag is `<sprite[:atlas]:sprite>`.

To put it simply, [`atlas`](https://minecraft.wiki/w/Atlas) is the category of sprite. In most situations, you'll use `minecraft:blocks` and `minecraft:items`. For special items, (block entities like decorated pot, chests, shulker boxes etc.) they maybe could use their own atlases like `minecraft:decorated_pots`, `minecraft:chests` and `minecraft:shulker_boxes`. You need to search for those special items' atlas (for example, you can check on game file: `asstes/minecraft/atlas` in version jar. (which is on `%appdata%\.minecraft\versions`))

`sprite` is almost like just a texture path on `assets/minecraft/textures`. For example, diamond block's texture is stored in `assets/minecraft/textures/block/diamond_block.png`, which `sprite` component is `minecraft:block/diamond_block`. So the format of diamond block's `<sprite>` tag is `<sprite:"minecraft:blocks":"minecraft:block/diamond_block">`.

### Custom Item
Each Custom item plugin has a slightly different method for saving sprites.