Format players' nicks and nametag.
> Commands: /pdp nick \<nick\> [color] [player]  
> Commands: /pdp nick off  
***
**Index:**  
- [Settings](#Settings)
- [Limits](#Limits)
- [Formats](#Formats)
- [Groups](#Groups)
- [Color Alias](#Color-Alias)
***
## Settings

```
Command-Alias: true
```

* **Command-Alias** - Allows players to customize colors using other languages or aliases. Can be change in CorePlus plugins messages.yml.
***
## Limits
By default, players cannot color their names or add color codes to their nicknames.  
`Bypass permission: playerdataplus.bypass.nick.colorcode`

```
Limits:
  Length: 8
  Black-List:
    - fuck
    - bitch
```
* **Length** - Custom string length limit for placeholder %nick%.
`Bypass permission: playerdataplus.bypass.nick.length`
* **Black-List** - Prevent players input some bad words in their nicks.  
`Bypass permission: playerdataplus.bypass.nick.blacklist`
***
## Formats
Formatting the nicks and adding player id in their nicks.  
```
Formats:
  CMI:
    Enable: false
    Update-Tablist: true
    Nick:
      Set: "&%color%%nick%(%player%)"
    Name-Plate:
      Prefix: "&%color%%nick% "
      Suffix: ""
      Color: "WHITE"
  DiscordSRV:
    Enable: false
    Set: "%nick%(%player%)"
  Commands: []
  Commands-Clear: []
```
* **[CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)**
  * **Enable** - Enable CMI nick formatting.
  * **Update-Tablist** - Updates the Tablist after a player changed his name.
  * **Nick** - The format of nick. Support placeholders. More information: [PlaceHolders](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders)
* **[DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/)** - Changing the Discord member nick if the player account is linked.
* **Commands** - Executed custom commands when players changed their nicks. More information: [Custom Commands](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands)
* **Commands-Clear** - Executed custom commands when players canceled their nicks.
***
## Groups
Defining the player"s default nick color.
> Permission: playerdataplus.nick.group.GROUP
```
Groups:
  default:
    Priority: 0
    Color: a
  VIP:
    Priority: 1
    Color: b
  MVP:
    Priority: 2
    Color: d
```
* **GROUP** - The name of the group, you can customize and add more.
* **Priority** - The priority of the group. If a player has multiple permissions, the highest will be chosen.
* **Color** - The default color of this group.