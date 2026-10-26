# Commands

All commands can be executed using `/playergov` or the aliases `/pg`, `/gov`, `/nation`, and `/n`.

## Commands

| Command | Description | Permission |
|---|---|---|
| `/pg reload` | Reload the PlayerGov configuration | `playergov.reload` |
| `/pg create <name>` | Create a nation | `playergov.ncreate` |
| `/pg disband <name>` | Disband your nation | `playergov.ndisband` |
| `/pg disband <name>` | Disband another player's nation | `playergov.ndisband.other` |
| `/pg info <name>` | View nation information | `playergov.info` |
| `/pg info <name>` | View another nation's information | `playergov.info.other` |
| `/pg transfer <nation> <player>` | Transfer your nation's ownership | `playergov.transfer` |
| `/pg transfer <nation> <player>` | Transfer another nation's ownership | `playergov.transfer.other` |
| `/pg description set <nation> <description>` | Set your nation's description | `PlayerGov.description.set` |
| `/pg description set <nation> <description>` | Set another nation's description | `PlayerGov.description.set.other` |
| `/pg description view <nation>` | View a nation's description | `PlayerGov.description.view` |
| `/pg description del <nation>` | Delete your nation's description | `PlayerGov.description.del` |
| `/pg description del <nation>` | Delete another nation's description | `PlayerGov.description.del.other` |

## Notes

- **Aliases:** `/pg`, `/gov`, `/nation`, and `/n` can replace `/playergov`.
- **OP:** Permission defaults to server operators.
- **Everyone:** Permission defaults to all players.
- **Custom nation limits:** Replace `<Limit>` with a number, such as `playergov.nationLimit.5`.