**Index:**  
- [/playerdataplus](#playerdataplus)
- [/playerdataplus help](#playerdataplus-help)
- [/playerdataplus reload](#playerdataplus-reload)
- [/playerdataplus version](#playerdataplus-version)
- [/playerdataplus nick \<nickName\> [color] [player]](#playerdataplus-nick-nickname-color-player)
- [/playerdataplus nick off <player>](#playerdataplus-nick-off-player)
***
＊<>: necessary, [ ]: optional  
### /playerdataplus | /pdp
Displays main command menu.
***
### /playerdataplus help
Shows command menu.
***
### /playerdataplus reload
`Permission: playerdataplus.command.reload`  
Reloads the configuration.
***
### /playerdataplus version
`Permission: playerdataplus.command.version`  
Checks the plugin version and updates.
***
### /playerdataplus nick \<nickName\> [color]
`Permission: playerdataplus.command.nick`  
Changes and formats player's nick name.
* **color** - Specifies the color of nick. Usable: 0\~9, a\~f, green, light_blue...  
`Permission: playerdataplus.command.nick.color`  
`Permission: playerdataplus.command.color.COLOR`.  
* **player** - Changes other player's nick.  
`Permission: playerdataplus.command.nick.other`  
***
### /playerdataplus nick \<off\> [player]
`Permission: playerdataplus.command.nick`  
Cancels player's nick name and set it to default format.
* **player** - Changes other player's nick.  
`Permission: playerdataplus.command.nick.other`  
***
## Dev-Features
### /playerdataplus clean [type]
`Permission: playerdataplus.command.clean`  
Cleans the expired data.
* **type** - The type of data.
***