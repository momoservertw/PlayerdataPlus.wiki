Format players' nicks and nametag.
> Commands: /pdp nick [nick] [color] [player]  
> Commands: /pdp nick off  
***
**Index:**  
- [Limits](#Limits)
- [Formats](#Formats)
- [Groups](#Groups)
- [Colors Correspond](#Colors-Correspond)
***
## Limits
The rule of nicks.
```
Limits:
  Length: 8
  Prevent-Color-Code: true
  Black-List:
    - fuck
    - bitch
```
* **Length** - Custom string length limit for placeholder %nick%.
`Bypass permission: playerdataplus.bypass.nick.length`
* **Prevent-Color-Code** - If the nickname contains a color code, the color code will be removed.
`Bypass permission: playerdataplus.bypass.nick.colorcode`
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
  * **Nick**
    * **Set** - The format of nick. Support placeholders.
More information: [PlaceHolders](https://github.com/momoservertw/CorePlus/wiki/PlaceHolders)
* **Commands** - Executed custom commands when players changed their nicks.  
More information: [Custom Commands](https://github.com/momoservertw/CorePlus/wiki/Custom-Commands)
* **Commands-Clear** - Executed custom commands when players canceled their nicks.
***
## Groups
Define the player's default nick color.
> Permission: playerdataplus.nick.color.GROUP
```
Groups:
  Default: "a"
  Custom:
    0: "a"
    1: "b"
    2: "d"
    3: "e"
```
* **Default** - The default nick color if player doesn't have any permission.
* **Custom** - The default nick color for a player who has color permission. The highest number of group name will be chosen.  
***
## Colors Correspond
The input words of colors when players are using commands to custom their nicks' color.
For example, /playerdataplus nick MyNick green
```
Colors:
  Correspond:
    a: "green"
    b: "aqua"
    c: "red"
    d: "light_purple"
    e: "yellow"
    f: "white"
    0: "black"
    1: "dark_blue"
    2: "dark_green"
    3: "dark_aqua"
    4: "dark_red"
    5: "dark_purple"
    6: "gold"
    7: "gray"
    8: "dark_gray"
    9: "blue"
```
***