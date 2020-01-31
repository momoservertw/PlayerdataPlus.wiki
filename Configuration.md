```
# --{ =-=-=-=-=-=-=-=-=-= PlayerdataPlus's Configuration Settings, by Momocraft =-=-=-=-=-=-=-=-=-= }--
Config-Version: 1
Log-Coloration: true
Debugging: false
Check-Updates: true

# Clean the old data and improve the server's performance.
# Player bypass permission: playerdataplus.bypass.clean
# More information: https://github.com/momoservertw/EntityPlus/wiki/Clean
Clean:
  # The default settings if you don't add any custom options.
  Default-Settings:
    # The default expiration days.
    Time: 60
    # It will automatic purge the old data when the server is starting.
    Auto-Clean:
      Enable: true
      Notify-On-Success: true
    Backup:
      Enable: true
      # The backup folder, support: plugin, custom
      Mode: 'plugin'
      # If you set the Mode to "custom", you can set this option like "C:\%title%".
      Custom-Path: '%title%'
      Name: 'yyyy-MM-dd HH-mm-ss'
      To-Zip: true
  Control:
    Logs:
      Enable: false
      Mode: source
      Path:
        - "logs"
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
    Playerdata:
      Enable: false
      Mode: source
      Target: uuid
      Path:
        - "world\playerdata\%uuid%.dat"
        - "world\stats\%uuid%.json"
        - "world\Advancements\%uuid%.json"
    Authme:
      Enable: false
      Mode: API
    CMI:
      Enable: false
      Mode: API
    MySQLPlayerDataBridge:
      Enable: false
      Mode: API
    Mycommand:
      Enable: false
      Mode: API
      Variables:
        - a
        - b
        - c
    SkinsRestorer:
      Enable: false
      Mode: API
    Custom-Example:
      Enable: false
      Mode: source
      Target: player
      Path:
        - "plugins\CustomPlugin\data\%player%"
    Custom-Example2:
      Enable: false
      Mode: command
      Target: player
      Command:
        - "customplugin removeuser %player%"

Message:
  prefix: '&7[&dPlayerdataPlus&7]&r '
  noPermission: '&cYou do not have permission to use that command!'
  configReload: '&aConfiguration(s) Reloaded!'
  unknownCommand: '&cUnknown command, See &e/playerdataplus help &cfor a list of commands.'
  PlayerdataPlus:
    Commands:
      title: "&8▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩ &d&lPlayerdataPlus &8▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩▩"
      help: "&a/playerdataplus help &8- &7This help menu."
      reload: "&a/playerdataplus reload &8- &7Reloads config file."
```