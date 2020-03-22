Clean the old data and improve the server's performance.
> Bypass permission:  
> - playerdataplus.bypass.clean.*  
> - playerdataplus.bypass.clean.TYPE  
> - playerdataplus.bypass.clean.playerdata  
> - ...  
***
**Index:**  
- [Settings](#Settings)
- [Server](#Server)
  -  [1. Logs](#1-Logs)
  -  [2. Playerdata](#2-Playerdata)
  -  [3. Regions](#3-Regions)
- [Plugins](#Plugins)
  -  [1. AuthMe](#1-AuthMe)
  -  [2. CMI](#2-CMI)
  -  [3. Discord](#3-CMI)
  -  [4. MySQLPlayerDataBridge](#4-MySQLPlayerDataBridge-Coming-soon)
  -  [5. MyCommand](#5-MyCommand-Coming-soon)
  -  [6. SkinsRestorer](#6-SkinsRestorer-Coming-soon)
  -  [7. ChatControlPro](#7-ChatControlPro-Coming-soon)
- [Custom](#Customs-Coming-soon)
  -  [1. Log-Example](#1-Log-Example)
  -  [2. Playerdata-Example](#2-Playerdata-Example)
  -  [3. Player-Example](#2-Player-Example)
***
## Settings
```
Config-Version: 3
Debugging: false
Check-Updates: true

Settings:
  Offline-Player:
    Priority-Order:
      - LuckPerms
      - CMI
      - Playerdata
  Expiry-Days: 60
  Log: true
  Max-Clean-Per-Data: 10000
  Timeout-Warning: true
  Auto-Clean:
    Enable: false
  Backup:
    Enable: true
    Mode: 'plugin'
    Folder-Name: 'Backup'
    Custom-Path: 'C:\Backup'
    To-Zip: true
```
* **Offline-Player**
  * **Priority-Order** - The sequence of checking offline player permission.
* **Config-Version** - The version of this configuration. It will automatically generate a new one if this config is out date.
* **Debugging** - If you want to see if the player data is out of date or bypassed, you can turn on the Debug mode.
* **Check-Updates** - Check the plugin updates when server starting and an operator joined the game.
* **Expiry-Days** - The expiration days of the data.
* **Log** - Create a detail log file in plugin folder.
* **Max-Clean-Per-Data** - It will clean up a limited amount of data once and then restart the clean process again. Set "0" to disable this feature.
* **Timeout-Warning** - If your "timeout-time" setting in spigot.yml is too low, it may cause the server to restart in the middle of cleaning. Please set a higher number of seconds based on the number of server players, especially for the first time.
* **Auto-Clean**
  * **Enable** - Automatic clean the old data when the server is starting.
* **Backup**
  * **Enable** - Backup the data in plugin folder, it only support some data types.
  * **Mode** - The backup folder, support: **plugin, custom**
  * **Folder-Name** - The name of the backup folder.
  * **Custom-Path** - Custom the backup path like "C:\Server". You need to set the Backup Mode to "custom".
  * **To-Zip** - Compress the backup folder to zip.
***
## Server
### 1. Logs
```
Logs:
 Enable: false
 Expiry-Days: 90
 Backup: true
```
* **Enable** - The default is true.
* **Expiry-Day** - You can specific the expiry day for each data.
* **Backup** - You can disable the backup feature for each data. The default is true.
***
### 2. Playerdata
```
Playerdata:
  Enable: false
```
***
### 3. Regions
```
Regions:
  Enable: false
  Residence-Bypass: true
  Worlds:
    - world
    - world_nether
    - world_the_end
  Ignore-Regions: []
  #  - 'world 8.8'
```
* **Residence-Bypass** - Bypass clean the regions which contain [Residences](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/). If you disable this option, you can still add the custom flag "bypassclean" to the residences to bypass the clean event.
* **Regenerate** - Regenerate the delete regions. (Coming soon...)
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
```
### 2. CMI
Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)  
Purge the player data.
```
CMI:
  Enable: false
```
### 3. DiscordSRV
Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/)  
Unlink the discord accounts.
```
DiscordSRV:
  Enable: false
```
### 4. MySQLPlayerDataBridge (Coming-soon...)
Need: [MySQLPlayerDataBridge](https://www.spigotmc.org/resources/mysql-player-data-bridge.8117/)  
Purge the player data between servers.
```
MySQLPlayerDataBridge:
  Enable: false
```
### 5. MyCommand (Coming-soon...)
Need: [MyCommand](https://dev.bukkit.org/projects/mycommand)  
Purge the player data and useless variables from player data.
```
MyCommand:
  Enable: false
  Variables:
    - a
    - b
    - c
```
* **Variables** - The variables from MyCommand's player data.
### 6. SkinsRestorer (Coming-soon...)
Need: [SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/)  
Purge the player skins cache.
```
SkinsRestorer:
  Enable: false
```
### 7. ChatControlPro (Coming-soon...)
Need: [ChatControlPro](https://www.spigotmc.org/resources/chatcontrol%E2%84%A2-the-ultimate-chat-plugin-500-000-downloads-1-2-5-1-14-4.271/)  
Purge the player settings like "ignore list" or warning points for violating rules/actions.
```
ChatControlPro:
  Enable: false
```
### 8. LuckPerms (Coming-soon...)
Need: [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)  
Purge the player permissions and groups.
```
LuckPerms:
  Enable: false
```
### 9. MyPet (Coming-soon...)
Need: [MyPet](https://www.spigotmc.org/resources/mypet.12725/)  
Purge the player's pet data.
```
MyPet:
  Enable: false
```
***
## Custom (Coming-soon...)
* **Expiry-Type**
  * **modify** - The target's last modified date.
  * **login** - The target player's last login date. It only support when target is "player", "uuid", "authme", "file-player", and "file-uuid". If you have [AuthMe](https://www.spigotmc.org/resources/authmereloaded.6269/), it will check the AuthMe's last login time.
* **Target**
  * **player** - Check all player names in the server.
  * **uuid** - Check all player UUIDs in the server.
  * **authme** - Check all players in the Authme database.
  * **file** - The files in the path.
  * **file-player** - The files of players in the path. And you can check their last login time or the bypass permission.
  * **file-uuid** - The files of player's UUIDs in the path. And you can check their last login time or the bypass permission.
* **Paths** - The target's source paths. If the path contains placeholder "%player%"and "%uuid%", it will
* **File-formats** - The target's file format. It will ignore other file formats.
* **Commands** - Execute some commands. You can use it to purge the data. 
### 1. Log-Example
```
Log-Example:
  Enable: false
  Target: file
  Expiry-Type: modify
  Paths:
    - "log"
  File-formats:
    - "log"
    - "gz"
```
### 2. Playerdata-Example
```
Playerdata-Example:
  Target: file-uuid
  Expiry-Type: modify
  Paths:
    - "world\playerdata"
    - "world_nether\playerdata"
    - "world_the_end\playerdata"
  File-formats:
    - "dat"
```
### 3. Player-Example
```
Player-Example:
  Enable: false
  Check-Target: uuid
  Expiry-Type: login
  Commands:
    - "customplugin removeuser %player%"
```
***