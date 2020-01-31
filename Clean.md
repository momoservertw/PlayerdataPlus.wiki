Clean the old data and improve the server's performance.
> Player bypass permission: playerdataplus.bypass.clean
***
**Index:**  
- [Default-Settings](#Default-Settings)
- [Server](#Server)
  -  [1. Logs](#1-Logs)
  -  [2. Playerdata](#2-Playerdata)
  -  [3. Regions](#3-Regions)
- [Plugins](#Plugins)
  -  [1. AuthMe](#1-AuthMe)
  -  [2. CMI](#2-CMI)
  -  [3. MySQLPlayerDataBridge](#3-MySQLPlayerDataBridge)
  -  [4. MyCommand](#4-MyCommand)
  -  [5. SkinsRestorer](#5-SkinsRestorer)
  -  [6. ChatControlPro](#6-ChatControlPro)
- [Examples](#Examples)
  -  [1. Custom-Example1](#1-Custom-Example1)
  -  [2. Custom-Example2](#2-Custom-Example2)
***
## Default-Settings
The default settings if you don't add any custom options.
```
Default-Settings:
  Time: 60
  Log: true
  Auto-Clean:
    Enable: true
    Notify: true
  Backup:
    Enable: true
    Mode: 'plugin'
    Custom-Path: '%title%'
    Name: 'yyyy-MM-dd HH-mm-ss'
    To-Zip: true
```
* **Time** - The default expiration days
* **Log** - Log the delete action in folder "Log".
* **Auto-Clean**
  * **Enable** - Enable the "Auto-Clean" feature. It will automatic purge the old data when the server is starting.
  * **Notify** - Print the message in the console.
* **Backup**
  * **Enable** - Enable the "Backup" feature. It will backup the data before deleted it. It only support mode "source" and some [Dependence​](https://github.com/momoservertw/PlayerdataPlus/wiki/Dependence) plugins.
  * **Mode** - The backup folder, support: **plugin, custom**
  * **Custom-Path** - The custom save path. If you set the Mode to "custom", you can set this option like "C:\%title%"
  * **Name** - The name of the backup file.
  * **To-Zip** - Compress the file to zip.
***
## Server
### 1. Logs
```
Logs:
  Enable: false
  Mode: source
  Target: file
  Path:
    - "logs"
  File-formats:
    - "log"
    - "gz"
```
* **Delete-Mode**
  * **API** - Only support the [Dependence​](https://github.com/momoservertw/PlayerdataPlus/wiki/Dependence) plugins.
  * **source** - Delete the target data from the path.
  * **command** - Execute commands to each target data.
* **Target**
  * **file** - The files in the path. It will check the file's last modified date.
  * **player** - The player names in the server. It will check the player's last login date. If you have [MySQLPlayerDataBridge](https://www.spigotmc.org/resources/mysql-player-data-bridge.8117/), it will check the players from it and then check the server's player data.
  * **uuid** - The plauer uuids in the server. It will check the player's last login date. If you have [MySQLPlayerDataBridge](https://www.spigotmc.org/resources/mysql-player-data-bridge.8117/), it will check the players from it and then check the server's player data.
* **Paths** - The target data's paths. You should select a folder if the target is "file".
* **File-formats** - The target data's file format.
### 2. Playerdata
```
Playerdata:
  Enable: false
  Mode: source
  Target: uuid
  Path:
    - "world\playerdata\%uuid%.dat"
    - "world\stats\%uuid%.json"
    - "world\Advancements\%uuid%.json"
```
### 3. Regions
If you have [Residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/), you can add custom flag "bypasspurge" to bypass the purge event.
```
Regions:
  Enable: false
  Regenerate: false
  Worlds:
    - world
    - world_nether
    - world_the_end
  Ignore-Regions: []
  #  - 'world -1.1'
  #  - 'world -1.18'
```
* **Regenerate** - Regenerate the delete regions.
* **Worlds** - The checking world list.
* **Ignore-Regions** - The ignore regions.
***
## Plugins
### 1. AuthMe
Need: [AuthMe](https://www.spigotmc.org/resources/authmereloaded.6269/)  
Purge the player accounts.
```
AuthMe:
  Enable: false
  Mode: API
```
### 2. CMI
Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)  
Purge the player data.
```
CMI:
  Enable: false
  Mode: API
```
### 3. MySQLPlayerDataBridge
Need: [MySQLPlayerDataBridge](https://www.spigotmc.org/resources/mysql-player-data-bridge.8117/)  
Purge the player data between servers.
```
MySQLPlayerDataBridge:
  Enable: false
  Mode: API
```
### 4. MyCommand
Need: [MyCommand](https://dev.bukkit.org/projects/mycommand)  
Purge the player data and useless variables from player data.
```
MyCommand:
  Enable: false
  Mode: API
  Variables:
    - a
    - b
    - c
```
* **Variables** - The variables from MyCommand's player data.
### 5. SkinsRestorer
Need: [SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/)  
Purge the player skins cache.
```
SkinsRestorer:
  Enable: false
  Mode: API
```
### 6. ChatControlPro
Need: [ChatControlPro](https://www.spigotmc.org/resources/chatcontrol%E2%84%A2-the-ultimate-chat-plugin-500-000-downloads-1-2-5-1-14-4.271/)  
Purge the player settings like "ignore list" or warning points for violating rules/actions.
```
ChatControlPro:
  Enable: false
  Mode: API
```
### 7. DiscordSRV
Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/)  
Unlink the discord accounts.
```
DiscordSRV:
  Enable: false
  Mode: API
```
### 8. LuckPerms
Need: [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)  
Purge the player permissions and groups.
```
LuckPerms:
  Enable: false
  Mode: API
```
### 9. MyPet
Need: [MyPet](https://www.spigotmc.org/resources/mypet.12725/)  
Purge the player's pet data.
```
MyPet:
  Enable: false
  Mode: API
```
***
## Examples
### 1. Custom-Example1
```
Custom-Example:
  Enable: false
  Mode: source
  Target: player
  Path:
    - "plugins\CustomPlugin\data\%player%"
```
### 2. Custom-Example2
```
Custom-Example2:
  Enable: false
  Mode: command
  Target: player
  Command:
    - "customplugin removeuser %player%"
```
***