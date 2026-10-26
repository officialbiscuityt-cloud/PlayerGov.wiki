`<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Commands</span></h1><p><span>PlayerGov commands can be executed using </span><code><span>/playergov</span></code><span> or any of its aliases: </span><code><span>/pg</span></code><span>, </span><code><span>/gov</span></code><span>, </span><code><span>/nation</span></code><span>, and </span><code><span>/n</span></code><span>.</span></p><h2><span>Command List</span></h2>
Command | Description | Permission
-- | -- | --
/pg reload | Reload the PlayerGov configuration | playergov.reload
/pg create <name> | Create a nation | playergov.ncreate
/pg disband <name> | Disband your nation | playergov.ndisband
/pg disband <name> | Disband another player's nation | playergov.ndisband.other
/pg info <name> | View nation information | playergov.info
/pg info <name> | View another nation's information | playergov.info.other
/pg transfer <nation> <player> | Transfer your nation's ownership | playergov.transfer
/pg transfer <nation> <player> | Transfer another nation's ownership | playergov.transfer.other
/pg description set <nation> <description> | Set your nation's description | PlayerGov.description.set
/pg description set <nation> <description> | Set another nation's description | PlayerGov.description.set.other
/pg description view <nation> | View a nation's description | PlayerGov.description.view
/pg description del <nation> | Delete your nation's description | PlayerGov.description.del
/pg description del <nation> | Delete another nation's description | PlayerGov.description.del.other

<h2><span>Notes</span></h2><ul><li><p><strong><span>Aliases:</span></strong><span> </span><code><span>/pg</span></code><span>, </span><code><span>/gov</span></code><span>, </span><code><span>/nation</span></code><span>, and </span><code><span>/n</span></code><span> can be used instead of </span><code><span>/playergov</span></code><span>.</span></p></li><li><p><strong><span>OP</span></strong><span> means the permission defaults to server operators.</span></p></li><li><p><strong><span>Everyone</span></strong><span> means the permission defaults to all players.</span></p></li><li><p><strong><span>Custom nation limits:</span></strong><span> Replace </span><code><span>&lt;Limit&gt;</span></code><span> with the desired limit value, such as </span><code><span>playergov.nationLimit.5</span></code><span>.</span></p></li><li><p><span>Commands and arguments should be verified against the actual implementation before release.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>`