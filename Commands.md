# Commands

All commands can be executed using `/playergov` or the aliases `/pg`, `/gov`, `/nation`, and `/n`.

## Commands

| Command                                      | Description                                    | Permission                        |
| -------------------------------------------- | ---------------------------------------------- | --------------------------------- |
| `/pg reload`                                 | Reload the PlayerGov configuration             | `playergov.reload`                |
| `/pg create <name>`                          | Create a nation                                | `playergov.ncreate`               |
| `/pg list`                                   | List all created nations                       | `playergov.list`                  |
| `/pg disband <name>`                         | Disband your nation                            | `playergov.ndisband`              |
| `/pg disband <name>`                         | Disband another player's nation                | `playergov.ndisband.other`        |
| `/pg info <name>`                            | View your nation's information                 | `playergov.info`                  |
| `/pg info <name>`                            | View another nation's information              | `playergov.info.other`            |
| `/pg transfer <nation> <player>`             | Transfer your nation's ownership               | `playergov.transfer`              |
| `/pg transfer <nation> <player>`             | Transfer another nation's ownership            | `playergov.transfer.other`        |
| `/pg description set <nation> <description>` | Set your nation's description                  | `playergov.description.set`       |
| `/pg description set <nation> <description>` | Set another nation's description               | `playergov.description.set.other` |
| `/pg description view <nation>`              | View a nation's description                    | `playergov.description.view`      |
| `/pg description del <nation>`               | Delete your nation's description               | `playergov.description.del`       |
| `/pg description del <nation>`               | Delete another nation's description            | `playergov.description.del.other` |
| `/pg member invite <nation> <player>`        | Invite a player to your nation                 | `playergov.invite`                |
| `/pg member accept`                          | Accept all pending nation invitations          | `playergov.member.accept`         |
| `/pg member deny`                            | Deny a pending nation invitation               | `playergov.member.deny`           |
| `/pg member list <nation>`                   | List members of a nation                       | `playergov.member.list`           |
| `/pg member kick <nation> <player>`          | Kick a player from your nation                 | `playergov.kick`                  |
| `/pg member kick <nation> <player>`          | Kick a player from another nation's membership | `playergov.adminkick`             |

## Notes

- **Aliases:** `/pg`, `/gov`, `/nation`, and `/n` can replace `/playergov`.
- **OP:** Permissions with an `op` default require operator status by default.
- **Everyone:** Permissions with a `true` default are available to all players by default.
- **Custom nation limits:** Replace `<Limit>` with a number, such as `playergov.nationLimit.5`.
- **Invitations:** `/pg member accept` accepts pending invitations, while `/pg member deny` denies invitations.
- **Admin permissions:** Permissions ending in `.other`, plus `playergov.admininvite`, `playergov.adminkick`, and `playergov.member.list`, are operator-default permissions.