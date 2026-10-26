<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Commands</span></h1><p><span>All commands can be executed using </span><code><span>/playergov</span></code><span> or one of its aliases: </span><code><span>/pg</span></code><span>, </span><code><span>/gov</span></code><span>, </span><code><span>/nation</span></code><span>, or </span><code><span>/n</span></code><span>.</span></p>
Command | Description | Permission | Default
-- | -- | -- | --
/pg reload | Reload the PlayerGov configuration | playergov.reload | OP
/pg create <name> | Create a nation | playergov.ncreate | Everyone
/pg disband <name> | Disband your nation | playergov.ndisband | Everyone
/pg disband <name> | Disband another player's nation | playergov.ndisband.other | OP
/pg info <name> | View nation information | playergov.info | Everyone
/pg info <name> | View another nation's information | playergov.info.other | OP
/pg transfer <nation> <player> | Transfer your nation's ownership | playergov.transfer | Everyone
/pg transfer <nation> <player> | Transfer another nation's ownership | playergov.transfer.other | OP
/pg description set <nation> <description> | Set your nation's description | PlayerGov.description.set | Everyone
/pg description set <nation> <description> | Set another nation's description | PlayerGov.description.set.other | OP
/pg description view <nation> | View your nation's description | PlayerGov.description.view | Everyone
/pg description del <nation> | Delete your nation's description | PlayerGov.description.del | Everyone
/pg description del <nation> | Delete another nation's description | PlayerGov.description.del.other | OP

<p><strong><span>Notes:</span></strong></p><ul><li><p><code><span>Everyone</span></code><span> means the permission is enabled by default according to the plugin configuration.</span></p></li><li><p><code><span>OP</span></code><span> means the permission defaults to server operators.</span></p></li><li><p><span>The exact subcommand syntax should match your implementation.</span></p></li><li><p><span>Permission names are case-sensitive in your configuration, so consider standardizing them to lowercase for consistency.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>