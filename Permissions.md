<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Commands</span></h1><p><span>All commands can be executed using </span><code><span>/playergov</span></code><span> or the aliases </span><code><span>/pg</span></code><span>, </span><code><span>/gov</span></code><span>, </span><code><span>/nation</span></code><span>, and </span><code><span>/n</span></code><span>.</span></p><h2><span>Commands</span></h2>
Command | Description | Permission
-- | -- | --
/pg reload | Reload the PlayerGov configuration | playergov.reload
/pg create <name> | Create a nation | playergov.ncreate
/pg list | List all created nations | playergov.list
/pg disband <name> | Disband your nation | playergov.ndisband
/pg disband <name> | Disband another player's nation | playergov.ndisband.other
/pg info <name> | View your nation's information | playergov.info
/pg info <name> | View another nation's information | playergov.info.other
/pg transfer <nation> <player> | Transfer your nation's ownership | playergov.transfer
/pg transfer <nation> <player> | Transfer another nation's ownership | playergov.transfer.other
/pg description set <nation> <description> | Set your nation's description | playergov.description.set
/pg description set <nation> <description> | Set another nation's description | playergov.description.set.other
/pg description view <nation> | View a nation's description | playergov.description.view
/pg description del <nation> | Delete your nation's description | playergov.description.del
/pg description del <nation> | Delete another nation's description | playergov.description.del.other
/pg member invite <nation> <player> | Invite a player to your nation | playergov.invite
/pg member accept | Accept all pending nation invitations | playergov.member.accept
/pg member deny | Deny a pending nation invitation | playergov.member.deny
/pg member list <nation> | List members of a nation | playergov.member.list
/pg member kick <nation> <player> | Kick a player from your nation | playergov.kick
/pg member kick <nation> <player> | Kick a player from another nation's membership | playergov.adminkick

<h2><span>Notes</span></h2><ul><li><p><strong><span>Aliases:</span></strong><span> </span><code><span>/pg</span></code><span>, </span><code><span>/gov</span></code><span>, </span><code><span>/nation</span></code><span>, and </span><code><span>/n</span></code><span> can replace </span><code><span>/playergov</span></code><span>.</span></p></li><li><p><strong><span>OP:</span></strong><span> Permissions with an </span><code><span>op</span></code><span> default require operator status by default.</span></p></li><li><p><strong><span>Everyone:</span></strong><span> Permissions with a </span><code><span>true</span></code><span> default are available to all players by default.</span></p></li><li><p><strong><span>Custom nation limits:</span></strong><span> Replace </span><code><span>&lt;Limit&gt;</span></code><span> with a number, such as </span><code><span>playergov.nationLimit.5</span></code><span>.</span></p></li><li><p><strong><span>Invitations:</span></strong><span> </span><code><span>/pg member accept</span></code><span> accepts pending invitations, while </span><code><span>/pg member deny</span></code><span> denies invitations.</span></p></li><li><p><strong><span>Admin permissions:</span></strong><span> Permissions ending in </span><code><span>.other</span></code><span>, plus </span><code><span>playergov.admininvite</span></code><span>, </span><code><span>playergov.adminkick</span></code><span>, and </span><code><span>playergov.member.list</span></code><span>, are operator-default permissions.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>