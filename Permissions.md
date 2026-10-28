# Permissions

| Permission | Description | Default |
|---|---|---|
| `playergov.*` | Admin permission for PlayerGov | OP |
| `playergov.reload` | Reload the PlayerGov configuration | OP |
| `playergov.ncreate` | Create a nation | Everyone |
| `playergov.ndisband` | Disband your nation | Everyone |
| `playergov.ndisband.other` | Disband another player's nation | OP |
| `playergov.info` | View your nation's information | Everyone |
| `playergov.info.other` | View another nation's information | OP |
| `playergov.list` | List all created nations | OP |
| `playergov.transfer` | Transfer your nation's ownership | Everyone |
| `playergov.transfer.other` | Transfer another nation's ownership | OP |
| `playergov.description.set` | Set your nation's description | Everyone |
| `playergov.description.set.other` | Set another nation's description | OP |
| `playergov.description.view` | View a nation's description | Everyone |
| `playergov.description.del` | Delete your nation's description | Everyone |
| `playergov.description.del.other` | Delete another nation's description | OP |
| `playergov.invite` | Invite a player to your nation | Everyone |
| `playergov.admininvite` | Invite a player to another nation's nation | OP |
| `playergov.member.list` | List members of a nation | OP |
| `playergov.kick` | Kick a player from your nation | Everyone |
| `playergov.adminkick` | Kick a player from another nation's membership | OP |
| `playergov.member.accept` | Accept pending nation invitations | Everyone |
| `playergov.member.deny` | Deny pending nation invitations | Everyone |
| `playergov.exemptFromBLockedNames` | Exempt from blocked nation names | Nobody |
| `playergov.nationLimit.<Limit>` | Set a custom nation limit; replace `<Limit>` with a number, e.g. `playergov.nationLimit.5` | Everyone |

## Notes

- **OP:** Requires operator status by default.
- **Everyone:** Available to all players by default.
- **Nobody:** Not granted to anyone by default.
- **Custom nation limits:** Replace `<Limit>` with a number, such as `playergov.nationLimit.5`.