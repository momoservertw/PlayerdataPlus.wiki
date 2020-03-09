Clean the old data and improve the server's performance.
> Bypass permission:  
> - playerdataplus.bypass.nick.*  
> - playerdataplus.bypass.nick.length  
> - playerdataplus.bypass.nick.purecolor  
> - playerdataplus.bypass.nick.blacklist
> - ...  
***
**Index:**  
- [Settings](#Settings)
- [Server](#Server)
  -  [1. Logs](#1-Logs)
  -  [2. Playerdata](#2-Playerdata)
  -  [3. Regions](#3-Regions)
***
## Limits
Format players' nick name and make chat messages more tidy.
```
Limits:
  Length: 8
  Pure-Color: true
  Black-List:
    - fuck
    - bitch
```
* **Length** - The input custom nick length. It does not include the regular formats in the configuration.  
Bypass permission: playerdataplus.bypass.nick.length
* **Pure-Color** - Prevent players input any color code in their nicks.  
Bypass permission: playerdataplus.bypass.nick.purecolor
* **Black-List** - Prevent players input some bad worlds in their nicks.  
Bypass permission: playerdataplus.bypass.nick.blacklist
***
## Formats
Commands: /playerdataplus nick <nick> [color] [formatting] [player]
More information: [https://github.com/momoservertw/PlayerdataPlus/wiki/Commands](https://github.com/momoservertw/PlayerdataPlus/wiki/Commands)
```
Formats:
  [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/):
    Enable: false
    Tablist-Update: true
    On: "&%color%%nick%(%player%)"
    Off: "&%color%%player%"
  [NameTagEdit](https://www.spigotmc.org/resources/nametagedit.3836/):
    Enable: false
    On:
      Prefix: "&%color%%nick% &f"
      Suffix: ""
    Off:
      Prefix: "&%color%"
      Suffix: ""
  Commands: []
  #  - /nick &%nick_color%%nick%(%player%)
  Commands-Off: []
  #  - /nick &%nick_color%%player%
```
* **CMI**
  * **Enable** - Enable CMI nick formatting.
  * **Tablist-Update** - Update the player name in tab list.
  * **On** - The format of nick when players changed their nicks.
  * **Off** - The format of nick  when players canceled their nicks.
* **NameTagEdit**
  * **Enable** - Enable NameTagEdit formatting.
  * **Tablist-Update** - Update the player name in tab list.
  * **On**
    * **Prefix** - The format of name tag prefix when players changed their nicks.
    * **Suffix** - The format of name tag suffix when players changed their nicks.
  * **Off**
    * **Prefix** - The format of name tag prefix when players canceled their nicks.
    * **Suffix** - The format of name tag suffix when players canceled their nicks.
* **Commands** - Executed custom command when players changed their nicks.  
More information: [custom commands](https://github.com/momoservertw/PlayerdataPlus/wiki/Custom-Commands)
* **Commands-Cancel** - Executed custom command when players canceled their nicks.
***
## Groups
```
  Groups:
    # The default nick color if player doesn't have any permission.
    Default: "a"
    # The default nick color for a player who has color permission. The highest number of group name will be chosen.
    # Permission: playerdataplus.nick.color.GROUP
    Custom:
      0: "a"
      1: "b"
      2: "d"
      3: "e"
```
* **** - 
***
## Colors-Correspond
```
  Colors:
    # The input words of colors when players are using commands to custom their nicks' color.
    # For example, /playerdataplus nick MyNick green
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