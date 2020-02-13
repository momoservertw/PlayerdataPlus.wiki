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
- [Plugins](#Plugins-Coming-soon)
  -  [1. AuthMe](#1-AuthMe)
  -  [2. CMI](#2-CMI)
  -  [3. MySQLPlayerDataBridge](#3-MySQLPlayerDataBridge)
  -  [4. MyCommand](#4-MyCommand)
  -  [5. SkinsRestorer](#5-SkinsRestorer)
  -  [6. ChatControlPro](#6-ChatControlPro)
- [Custom](#Customs-Coming-soon)
  -  [1. Log-Example](#1-Log-Example)
  -  [2. Playerdata-Example](#2-Playerdata-Example)
  -  [3. Player-Example](#2-Player-Example)
***
## Settings
```
Settings:
  Expiry-Days: 60
  Log: true
  Check-Type: Authme
  Auto-Clean:
    Enable: false
  Backup:
    Enable: true
    Mode: 'plugin'
    Custom-Path: 'C:\Backup'
    Name-Format: 'yyyy-MM-dd'
    To-Zip: true
```
* **Expiry-Days** - The expiration days of the data.
* **Log** - Log the cleaned list.
* **Auto-Clean**
  * **Enable** - Enable the "Auto-Clean" feature. It will automatic purge the old data when the server is starting.
* **Backup**
  * **Enable** - It will backup the data files. Only support Check-Target "file", "file-player", "file-uuid", and some [Dependence​](https://github.com/momoservertw/PlayerdataPlus/wiki/Dependence) plugins.
  * **Mode** - The backup folder, support: **plugin, custom**
  * **Custom-Path** - The custom backup path like "C:\Backup". You need to set the Mode to "custom".
  * **Name-Format** - The name of the backup folder.
  * **To-Zip** - Compress the file to zip.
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
  Ignore-Regions:
    - 'world 0.0'
    - 'world 0.-1'
    - 'world -1.0'
    - 'world -1.-1'
```
* **Residence-Bypass** - Bypass clean the regions which contain [Residences](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/). And you can add custom flag "bypassclean" to bypass the clean event if you disable the option "Residence-Bypass".
* **Regenerate** - Regenerate the delete regions. (Coming soon...)
* **Worlds** - The checking world list.
* **Ignore-Regions** - The ignore regions.
***
## Plugins (Coming soon...)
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
### 3. MySQLPlayerDataBridge
Need: [MySQLPlayerDataBridge](https://www.spigotmc.org/resources/mysql-player-data-bridge.8117/)  
Purge the player data between servers.
```
MySQLPlayerDataBridge:
  Enable: false
```
### 4. MyCommand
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
### 5. SkinsRestorer
Need: [SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/)  
Purge the player skins cache.
```
SkinsRestorer:
  Enable: false
```
### 6. ChatControlPro
Need: [ChatControlPro](https://www.spigotmc.org/resources/chatcontrol%E2%84%A2-the-ultimate-chat-plugin-500-000-downloads-1-2-5-1-14-4.271/)  
Purge the player settings like "ignore list" or warning points for violating rules/actions.
```
ChatControlPro:
  Enable: false
```
### 7. DiscordSRV
Need: [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/)  
Unlink the discord accounts.
```
DiscordSRV:
  Enable: false
```
### 8. LuckPerms
Need: [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)  
Purge the player permissions and groups.
```
LuckPerms:
  Enable: false
```
### 9. MyPet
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