# PlayerGov Permissions

PlayerGov uses permissions to control access to nation management commands and administrative features. Permissions can be assigned to players and groups using a permissions plugin such as LuckPerms.

## Permission List

| Permission | Description | Default |
|---|---|---|
| `playergov.*` | Administrative permissions for PlayerGov | Not specified |
| `playergov.reload` | Allows reloading the PlayerGov configuration | OP |
| `playergov.ncreate` | Allows creating a nation | Everyone |
| `playergov.ndisband` | Allows disbanding your nation | Everyone |
| `playergov.ndisband.other` | Allows disbanding another player's nation | OP |
| `playergov.info` | Allows viewing nation information | Everyone |
| `playergov.info.other` | Allows viewing another nation's information | OP |
| `playergov.transfer` | Allows transferring your nation's ownership | Everyone |
| `playergov.transfer.other` | Allows transferring another nation's ownership | OP |
| `PlayerGov.description.set` | Allows setting your nation's description | Everyone |
| `PlayerGov.description.set.other` | Allows setting another nation's description | OP |
| `PlayerGov.description.view` | Allows viewing a nation's description | Everyone |
| `PlayerGov.description.del` | Allows deleting your nation's description | Everyone |
| `PlayerGov.description.del.other` | Allows deleting another nation's description | OP |
| `PlayerGov.exemptFromBLockedNames` | Exempts players from blocked nation names | Nobody |
| `PlayerGov.nationLimit.<Limit>` | Allows customizing a player's nation limit| Everyone |

## Default Values

| Default | Meaning |
|---|---|
| `Everyone` | Granted to everyone by default |
| `Nobody` | Not granted to anyone by default |
| `OP` | Granted to server operators by default |

## LuckPerms Examples

### Grant a permission to a player

`/lp user <player> permission set playergov.ncreate true`

### Deny a permission to a player

`/lp user <player> permission set playergov.ncreate false`

### Grant a permission to a group

`/lp group admin permission set playergov.ndisband.other true`

### Set a custom nation limit

`/lp user <player> permission set PlayerGov.nationLimit.5 true`

This example grants the numbered permission for a nation limit of 5, provided PlayerGov recognizes that permission.