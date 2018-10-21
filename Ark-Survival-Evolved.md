# Config Files
```
serverfiles/ShooterGame/Saved/Config/LinuxServer/GameUserSettings.ini
serverfiles/ShooterGame/Saved/Config/LinuxServer/Game.ini
```

# Change Map

You can change the map by editing the instance config `lgsm/config-lgsm/arkserver.cfg`.

Simply add the line `defaultmap="MAP_NAME_HERE"`. You can find a official map list right below.

### Official Map Names:
* TheIsland
* TheCenter
* Ragnarok
* ScorchedEarth_P
* Aberration_P

# Adding Mods

Add `-automanagedmods` to the [[start parameters]].

Next edit `GameUserSettings.ini`, adding the following line under `[ServerSettings]`.
```
ActiveMods=[workshopID],[workshopID],[workshopID],[workshopID]
```

Next edit `Game.ini` and add the following section. <-- Doing this will auto download mods.
```
[ModInstaller]
ModIDS=[workshopID]
ModIDS=[workshopID]
ModIDS=[workshopID]
ModIDS=[workshopID]
```
Replace `[workshopID]` with required workshop ID's.

All workshop mods can be found here http://steamcommunity.com/app/346110/workshop/.

# Collections
Collection Ids won't work directly. You need to have all the ids of the mods you want to use. One tool for getting the ids can be found here: https://tools.rusty.info/tools/stcolids/