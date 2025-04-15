# Welcome to the MCastle Wiki!

This wiki contains a small feature list and all relevant aspects to set up MCastle for yourself! (In-Code Comments are added with new commits and release 1.0).

# General Settings

It is **highly recommended** so play MCastle with the following Minecraft Config settings:

#1 : A feature is included that makes this gamerule necessary

config (level.dat)
```
doMobLoot: false #1
doMobSpawning: false #1
doImmediateRespawn: true #1
spawnRadius: 1 #Personal preference
announceAdvancements: false #Personal preference
```
server.properties
```
allow-nether=false #The players shouldn't have a chance to complete the entire game, should they?
difficulty=hard #1
level-name=world #1!!
```
It is no problem to install a map in order to play MCastle on it. Simply rename the map folder to “world”.