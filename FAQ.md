FAQ:

HOW DO I PLAY THE MISSION?

Dynamic Bulwarks is a multiplayer mission but you can it play by yourself. To play single player go to the server browser in ARMA 3 and select "Host Server" at the top. Just host a LAN server and click OK. Now select the map for the mission that you downloaded and select Dynamic Bulwarks from the list of missions.

No mods are required to play this mission. We do recommend using Enhanced Movement for an even more enjoyable experience but it's not at all necessary. 



HOW DO I CHANGE MAPS?

Here's a video on how to change maps: https://www.youtube.com/watch?v=TGO9gPLBUyo



DO MODS WORK?

If the mod adds equipment like guns and items then they should appear as loot that you can find on the ground. Also modded armoured vehicles should appear.

Ace Medical does cause problems with medikits automatically reviving you. There is an Ace compatible version on the workshop but it's not created by us and may be out of date.

TFAR is supported by the mission as of version 1.5 (if TFAR is running a TFAR radio will be automatically added to your radio slot)



HOW DO I CHANGE THE UNITS THAT SPAWN?

You can do it from the editMe.sqf. We have a few lists that we made for this.

For example, if you want NATO troops instead of vipers then change:

HOSTILE_LEVEL_3 = List_Viper;

To:

HOSTILE_LEVEL_3 = List_NATO;

If you want you can put your own class names in an array there instead of using our lists, like so:

HOSTILE_LEVEL_1 = {"unit_1", "unit_2", "unit_3"};



HOW DO I CHANGE MISSION PARAMETERS?

From the lobby where you select your slot you should see the "Parameters" button in the top right. The local MP host or dedicated server Admin can modify these settings.