<pre><code># Supported placeholders in commands:
#   %player% is replaced with the player name.
#   %uuid% is replaced with the player's uuid.
#
# For example, if you want to delete the playerdata in special plugin:
# ExamplePlugin1:
#   enable: false
#   olderThan: 90
#   Source:
#   - plugins\ExanplePlugin1\userdata\%uuid%.yml
#   bypass-permission: playerdataplus.bypass.exampleplugin1
#
# Using commands to delete the data from database. Very useful in MySQL database.
# ExamplePlugin2:
#   enable: false
#   olderThan: 90
#   remove-command:
#   - /exampleplugin2 purge %player%
#   bypass-permission: playerdataplus.bypass.exampleplugin2

# This is used to determine what version of the config you are using.
# Please do not change this as it may cause issues with your config.
config-Version: 1

Language: 'English'
CheckForUpdates: true
Log-Coloration: true
Debugging-Mode: false

# You can using command /pp remove  to remove the data if you disable the auto-clean.
auto-clean:
  enable: false
  notifyOnSuccess: true

# The permisssion to  bypass the old data purging.
bypass-permission: playerdataplus.bypasspurge

#These are optional dependencies, only change these if you are looking to use them in conjunction with ItemJoin, changing the values will require a server restart.
Vault: true
PlaceholderAPI: true

# You can add any plugin you want.
clean:
  logs:
    enable: false
    olderThan: 30
  playerdata:
    enable: false
    olderThan: 90
    Source:
    - world\playerdata\%uuid%.dat
    - world\stats\%uuid%.json
    - world\Advancements\%uuid%.json
  Essentials:
    enable: false
    olderThan: 90
    Source:
    - plugins\Essentials\userdata\%uuid%.yml
  CMI:
    enable: false
    olderThan: 90
    remove-command:
    - '/cmi removeuser %uuid%'
  MySQLPlayerDataBridge:
    enable: false
    olderThan: 90
    remove-command:
    - '/mpdb delete %player%'
  McMMO:
    enable: false
    olderThan: 90
    remove-command:
    - '/mcremove %player%'
  Mycommand:
    enable: false
    olderThan: 90
    remove-command:
    - '/mycmd-playerdata deleteaccount %uuid%'
  SkinsRestorer:
    enable: false
    olderThan: 90
    remove-command:
    - '/sr drop %player%'
  Houses:
    enable: false
    olderThan: 90
    remove-command:
    - '/house delete %player%'
  SuperProtect:
    enable: false
    olderThan: 90
    remove-command:
    - '/protect purge %player%'
</code></pre>