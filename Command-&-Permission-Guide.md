## Table
| command | information | argument | permission |
| ------- | ----------- | -------- | ---------- |
| `/chatitemsprite` | Allows access to ChatItemSprite commands | _this table_ | `chatitemsprite.command` |
| `/chatitemsprite help` | Shows help information | _on table_ | `chatitemsprite.command.help` |
| `/chatitemsprite help settings` | Shows settings help | _right below_ | `chatitemsprite.command.help.settings` |
| `/chatitemsprite help settings sprite` | Shows sprite settings help | N/A | `chatitemsprite.command.help.settings.sprite` |
| `/chatitemsprite reload` | Reloads the ChatItemSprite plugin | N/A | `chatitemsprite.command.reload` |
| `/chatitemsprite version` | Checks the latest ChatItemSprite version | N/A | `chatitemsprite.command.version` |
| `/chatitemsprite settings` | Modifies config settings | _right below_ | `chatitemsprite.command.settings` |
| `/chatitemsprite settings display-mode` | Modifies `item.display-mode` setting | `both`, `sprite-only`, `text-only` | `chatitemsprite.command.settings.display-mode` |
| `/chatitemsprite settings vanilla-fallback` | Modifies `item.unsupported-vanilla-item-fallback` setting | `text`, `none` | `chatitemsprite.command.settings.vanilla-fallback` |
| `/chatitemsprite settings custom-fallback` | Modifies `item.unsupported-custom-item-fallback` setting | `raw`, `text`, `none`| `chatitemsprite.command.settings.custom-fallback` |
| `/chatitemsprite settings sprite` | Edits `define-sprites` | _right below_ | `chatitemsprite.command.settings.sprite` |
| `/chatitemsprite settings sprite set` | Adds or sets defined sprites in `define-sprites` | `<key> <value>` | `chatitemsprite.command.settings.sprite.set` |
| `/chatitemsprite settings sprite remove` | Removes defined sprites from `define-sprites` | `<key>` | `chatitemsprite.command.settings.sprite.remove` |