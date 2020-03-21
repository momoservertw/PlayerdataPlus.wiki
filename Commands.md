**Index:**  
- [/playerdataplus](#playerdataplus)
- [/playerdataplus help](#playerdataplus-help)
- [/playerdataplus reload](#playerdataplus-reload)
- [/playerdataplus version](#playerdataplus-version)
- [/playerdataplus clean [type]](#playerdataplus-clean-type)
- [/playerdataplus nick \<nickName\> [color] [bypass] [player]](#playerdataplus-nick-nickname-color-bypass-player)
- [/playerdataplus nick \<color\>](#playerdataplus-nick-color)
- [/playerdataplus nick off](#playerdataplus-nick-off-player)
***
＊<>: necessary, []: optional  
### /playerdataplus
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
### /playerdataplus clean [type]
`Permission: playerdataplus.command.clean`  
Cleans the expired data.
* **type** - The type of data.
***
### /playerdataplus nick \<nickName\> [color] [bypass] [player]
`Permission: playerdataplus.command.nick`  
Changes and formats player's nick name.
* **color** - Specifies the color of nick. Usable: 0\~9, a\~f, green, light_blue...  
`Permission: playerdataplus.command.nick.color`  
`Permission: playerdataplus.command.color.COLOR`  
* **bypass** - Bypass the limits of formatting like length and block-list.  
`Permission: playerdataplus.command.nick.bypass`  
* **player** - Changes a player's nick. You need to add his name at the end of the command. 
`Permission: playerdataplus.command.nick.other`  
***
### /playerdataplus nick \<color\>
`Permission: playerdataplus.command.nick`  
`Permission: playerdataplus.command.nick.color`  
`Permission: playerdataplus.command.color.COLOR`  
Changes the color of player's nick name.
***
### /playerdataplus nick off [player]
`Permission: playerdataplus.command.nick`  
Cancels player's nick name and set it to default format.
***