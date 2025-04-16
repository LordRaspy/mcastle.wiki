# Setting up the server

MCastle is developed on a Paper 1.20.6-130 server. <br>
It is **necessary** to use a [paper server](https://papermc.io/) because script and SkBee can work differently with spigot servers.

# Installing the plugins
1. SkBee and Skript are included in the [release folder](https://github.com/LordRaspy/mcastle/releases). <br>
It is recommended to use these versions. <br>
2. After the plugins have been installed and the server has been restarted, the configuration of SkBee and Skript can be replaced by the one in the code (if the version is the same). <br> 
This is not necessary, it only changes the notification settings and gives admins the option to use the “!” token in the game. <br>
3. Copy the scripts to the scripts folder of Skript. <br>
For reference, The GitHub repository is already a set up version of the MCastle gamemode. But since it contains the variables of my test server, please just follow these steps and use a release build. This is better for the overall performance of the server. <br>
4. Restart the server so Skript loads the new scripts (or use /sk reload all ingame).


# General settings

It is **highly recommended** to play MCastle with the following Minecraft configuration settings:

#1 : There is a feature included that makes this game rule necessary

config (level.dat)
```
doMobLoot: false #1
doMobSpawning: false #1
doImmediateRespawn: true #1
spawnRadius: 1 #Personal setting
announceAdvancements: false #Personal setting
```
server.properties
```
allow-nether=false #Players should have no chance to finish the whole game, right?
difficulty=hard #1
level-name=world #1!!!!
```
It is no problem to install a map to play MCastle on it. Just rename the map folder to “world” and you're ready to go.

# Ingame Settings
These are commands that must be executed **in-game** before the server is ready. <br>
1. **/Admin [player]**. <br>
Admin players can see in the dark, skip various checks and execute commands that normal players are not allowed to do. Admins should **not** participate in the normal game. <br>
2. **/AddCity [string]**. <br>
Players should have a place where they can rest. Otherwise they will always die of corruption. <br>
3. **/RespawnPoint** <br>
The global respawn point is the point where players respawn after they have reached their maximum number of deaths. <br>
4. **/SetMobSpawn [string]** <br>
With this command an admin can add a location to the wave mob-spawn. With /RemoveMobSpawn and /GetMobSpawn this is the only active task of an admin. <br>
5. **/Darkness** <br>
Here you can spawn waves or activate/deactivate the automatic wave system. <br>
6. **/SetPrayerpoint [string]** <br>
If players are to have access to more power from the start, it is necessary to set a point at which they can pray. <br> <br>
There are already many useful admin commands in the game. With the command **/allcommands** they are visible to everyone.

# Config

Setting values in the configuration and thus customizing the entire game mode requires some knowledge. <br>
As scripts do not support a global configuration file, you have to go through each individual script and check whether the changed variable occurs more than once.