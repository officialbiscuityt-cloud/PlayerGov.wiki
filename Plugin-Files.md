# Plugin Files
Hey, ready to begin your adventure with **PlayerGOV**? I heard that, "YES!", Glad you're excited! Below you will find the configuration & other plugin files and a guide to help you with them!

## Admin Settings

### Blocked Nation Names 
`blockedNationNames:`  Use this to add a list of blocked names you don't want. We suggest IRL nations (To prevent controversial discussion) and inappropriate names you wouldn't want on your server added to this list. 

### Disband After Ban 
`disbandAfterBan:`Use this to disband nations when a player is banned! 

### Nation Limit
`nationLimit:` Use this to globally limit your allowed nation amount. (This can also be done with permissions)

- Plugin limit on permissions made globally is infinite (-1 can be set to make unlimited) 
- Plugin limit on limits made through the permissions is 100 (-1 can be set to make it unlimited)

## Other Settings

### Messages
Use the section of the config (Pictured below) to make changes to messages. (It supports Minecraft & chat formatting) 
```messages:
  prefix: "&7[&6PLAYERGOV&7]"
  nation-created: "&aNation &e%nation% &ahas been created!"
  nation-disbanded: "&cNation &e%nation% &chas been disbanded!"
  name-blocked: "&4The nation name %nation% is blocked on this server!"
  nation-transferred: "&aNation &e%nation% &awas transferred by &e%player% &ato &e%target%"
  unknown-nation: "&e%nation% &cdoes not exist!"

  unknown-player: "&cUnknown Player"
  playerExceedsAllowedNations: "&cYou have too many nations! Please use /pg disband to remove one!"
  targetPlayerExceedsAllowedNations: "&e%target% &chas too many nations! Nation was not transferred!"

  setDescription: "&aDescription for &e%nation% &aset!"
  deletedDescription: "&cDescription for &e%nation% &cdeleted"```