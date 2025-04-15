# Setting up the Server

MCastle is developed on a paper 1.20.6-130 Server. <br>
It is **necessary** to use a [paper server](https://papermc.io/) because Skript and SkBee may work different with Spigot Servers.

# Installing the Plugins
1. SkBee and Skript are included in the /plugins folder of the [code](https://github.com/LordRaspy/mcastle/tree/main/plugins). <br>
It is recommended to use these versions. <br>
2. After the plugins have been installed and the server has been restarted, the config of SkBee and script can be replaced with the one in the code (if the version is the same). <br> 
This is not necessary, it only changes the notification settings and gives admins the possibility to use the “!” token ingame. <br>
3. Copy paste the [Skripts](https://github.com/LordRaspy/mcastle/tree/main/plugins/Skript/scripts) into the scripts folder of Skript. The GitHub repository is already a set-up version of the MCastle gamemode. However, as it contains the variables of my test-server please just follow these steps. It is better for the overall server performance.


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
It is no problem to install a map in order to play MCastle on it. Simply rename the map folder to “world” and you're good to go.

# Ingame Settings
These are commands that **need** to be executed ingame before the server is ready. <br>
1. **/Admin [player]**. <br>
Admin players are able to see in the darkness, skip various checks and execute Commands that normal players are not permitted to. Admins should **not** be contributing in the normal game. <br>
2. **/AddCity [string]**. <br>
The players should have a spot where they can rest. Otherwise they'll always die from corruption. <br>
3. **/RespawnPoint** <br>
The global RespawnPoint is the point where player's respawn after they've reached their max. death amount. <br>
4. **/SetMobSpawn [string]** <br>
This command allows a admin to add a location to the wave mob-spawn. With /RemoveMobSpawn and /GetMobSpawn this is the only active responsibility of an admin. <br>
5. **/Darkness** <br>
Here you can spawn waves or activate/deactivate the automatic wave system. <br>
6. **/SetPrayerpoint [string]** <br>
If the players should have access to more power from the start, it is necessary to set a point where they can pray. <br> <br>
There are plenty of useful admin commands already ingame. With the **/allcommands** command everyone is able to see them.

# Config

Configuring values in the configuration and thus customizing the entire game mode requires some knowledge. <br>
As script does not support a global configuration file, you have to go through each individual script and check whether the changed variable appears more than once.