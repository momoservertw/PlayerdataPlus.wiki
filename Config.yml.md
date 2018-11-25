<pre><code>
# Supported placeholders in commands:
#   %player% is replaced with the player name.
#   %uuid% is replaced with the player's uuid.
#
# For example, if you want to delete the playerdata in special plugin:
#  ExamplePlugin1: 
#    enable: false
#    olderThan: 90
#    Source:
#    - plugins\ExanplePlugin1\userdata\%uuid%.yml
#    bypass-permission: playerdataplus.bypass.exampleplugin1
#
# Using commands to delete the data from database. Very useful in MySQL database. 
#  ExamplePlugin2: 
#    enable: false
#    olderThan: 90
#    remove-command:
#    - /exampleplugin2 purge %player%
#    bypass-permission: playerdataplus.bypass.exampleplugin2

updater:
  checkForUpdates: true
  notifyOnJoin: true

# You can using command /pp remove <name/all> to remove the data if you disable the auto-clean.  
auto-clean:
  enable: false
  notifyOnSuccess: true
  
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
    bypass-permission: playerdataplus.bypass.playerdata
  Essentials:
    enable: false
    olderThan: 90
    Source:
    - plugins\Essentials\userdata\%uuid%.yml
    bypass-permission: playerdataplus.bypass.essentials
  CMI:
    enable: false
    olderThan: 90
    remove-command:
    - '/cmi removeuser %uuid%'
    bypass-permission: playerdataplus.bypass.essentials
  MySQLPlayerDataBridge: 
    enable: false
    olderThan: 90
    remove-command:
    - '/mpdb delete %player%'
    bypass-permission: playerdataplus.bypass.mysqlplayerdatabridge
  McMMO:
    enable: false
    olderThan: 90
    remove-command:
    - '/mcremove %player%'
    bypass-permission: playerdataplus.bypass.mcmmo
  Mycommand:
    enable: false
    olderThan: 90
    remove-command:
    - '/mycmd-playerdata deleteaccount %uuid%'
    bypass-permission: playerdataplus.bypass.mycommand
  SkinsRestorer:
    enable: false
    olderThan: 90
    remove-command:
    - '/sr drop %player%'
    bypass-permission: playerdataplus.bypass.skinsrestorer
  Houses:
    enable: false
    olderThan: 90
    remove-command:
    - '/house delete %player%'
    bypass-permission: playerdataplus.bypass.houses
</code></pre>