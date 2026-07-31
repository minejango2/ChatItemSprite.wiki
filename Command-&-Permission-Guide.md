# 3.0.0
WIP

# ~2.2.0
## Basic Commands
_note: you can use `/cis` for alias_
| Command | Description |
|---------|-------------|
| `/chatitemsprite help` | Print help messages |
| `/chatitemsprite reload` | Reload the configuration |
| `/chatitemsprite version` | see the version of ChatItemSprite plugin |

## Basic Permissions
| Permission | Default | Description |
|------------|---------|-------------|
| `chatitemsprite.use` | true (everyone) | permission for using `[item]` in chat. if you set to false for this, `[item]` keyword won't be converted |
| `chatitemsprite.commnad` | OP | base permission of `/chatitemsprite` and ChatItemSprite commands. subcommand **requires** this permission |
| `chatitemsprite.command.help` | OP | permission of `/chatitemsprite help` |
| `chatitemsprite.command.reload` | OP | permission of `/chatitemsprite reload` |
| `chatitemsprite.command.version` | OP | permission of `/chatitemsprite version` |