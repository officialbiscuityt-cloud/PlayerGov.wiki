# PlayerGov Commands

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

## Permissions

| Permission | Description | Default |
|---|---|---|
| `playergov.*` | Administrative permissions for PlayerGov | Not specified |
| `playergov.reload` | Reload the plugin configuration | OP |
| `playergov.ncreate` | Create a nation | Everyone |
| `playergov.ndisband` | Disband your nation | Everyone |
| `playergov.ndisband.other` | Disband another player's nation | OP |
| `playergov.info` | View nation information | Everyone |
| `playergov.info.other` | View another nation's information | OP |
| `playergov.transfer` | Transfer your nation's ownership | Everyone |
| `playergov.transfer.other` | Transfer another nation's ownership | OP |
| `PlayerGov.description.set` | Set your nation's description | Everyone |
| `PlayerGov.description.set.other` | Set another nation's description | OP |
| `PlayerGov.description.view` | View a nation's description | Everyone |
| `PlayerGov.description.del` | Delete your nation's description | Everyone |
| `PlayerGov.description.del.other` | Delete another nation's description | OP |
| `PlayerGov.exemptFromBLockedNames` | Bypass blocked nation names | Disabled |
| `PlayerGov.nationLimit.<Limit>` | Customize a player's nation limit | Everyone |

## Notes

- **Aliases:** `/pg`, `/gov`, `/nation`, and `/n` can replace `/playergov`.
- **OP:** Permission defaults to server operators.
- **Everyone:** Permission defaults to all players.
- **Custom nation limits:** Replace `<Limit>` with a number, such as `playergov.nationLimit.5`.