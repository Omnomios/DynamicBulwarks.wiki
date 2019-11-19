Welcome to the DynamicBulwarks wiki!

ABOUT:

You start in a random town with no equipment and have to quickly find a weapon and other loot to defend yourself against ever increasingly difficult waves of enemies. Killing enemies will earn you points that you can use to purchase structures and other supports to build and defend your Bulwark and survive the unending hordes of hostiles.

Visit our Discord server: https://discord.gg/fEbp7zH

Other Maps:

Altis
Stratis
Malden 2035
Weferlingen Summer
Weferlingen Winter

Here's a tutorial on how to manually change maps yourself: https://www.youtube.com/watch?v=TGO9gPLBUyo

Modified Bulwarks Missions:
Official Missions:
Dynamic Bulwarks: Cold War (Global Mobilization DLC units and equipment only)
Dynamic Bulwarks: Zombies

Community Ports (Likely using older versions of the mission and may be missing some features):

ACE- & TFAR-Version by "Hi, I'm Ben!"
There is Only War Mod (Warhammer 40k) port by TAUXV9
Military Surplus (With more build options) by Sith Deciever
Dynamic Bulwarks Extended (Takistan) by KillerStudio
WW2 (IFA3) by Tiwaz

FEATURES:

Horde / Survival Mode - Waves of enemies that get harder as you go starting at infantry armed with pistols and ending in Armored Vehicles (number of waves configurable in Mission Parameters)
Base Building - Build your own defences by purchasing structures at the Bulwark box
Looting - Almost every item in the game can be found as random loot that rewards the player for exploring buildings and leaving the safety of the Bulwark
Random Locations - You will start in a random building in a random city
Special Waves - Suicide Bombers, Night time, Civilians, Drone attacks and more can occur at random.
Coop Multiplayer - Play with up to 25 others
Auto Balancing - More players means more enemies! (Adjustable in mission Parameters)
Mods - Items from most mods should automatically be included in the loot that you can find
Maps - Works on all maps that make use of Locations (Details and instructions below!)
Unique Supports - Air Strikes, Predator Drones, Experimental substances to improve your performance and more - we have it all and it's available to purchase from the Bulwark box
Points System - Earn points as you take out hostiles and spend them on structures and supports at the Bulwark box
Mission Parameters - In your mission lobby, select the "Parameters" button to change mission options and adjust the mission difficulty
EditMe file - Go to the EditMe.sqf file in the mission folder to add buildings to purchase, adjust prices, change hostiles and more.
Marksman Slot - Because you always have to have a marksman slot
Air Drops - Between rounds an Air Drop will deliver ammo for the weapons of whoever claims it
Zeus - Server admin has access to Zeus
A Table - Enjoy

SUPPORTS:

(TO USE SUPPORTS PRESS 0 THEN 8 AND SELECT FROM THE MENU)
Recon UAV - Shows All hostiles on the map until shot down
Paratroopers - AI Reinforcements
Predator Drone - Take control of a UAV armed with Skalpel Missiles
Missile CAS - Calls in a CAS run wherever you are looking or by clicking on a location on the map
Mine Cluster Shell - Call in a Mine Cluster Shell to create an instant mine field
Rage Stimpack - No need to reload, unlimited ammo, invicibility and increased speed for a short time.
ARMAKART TM - 1 minute in an invincible Go-Kart with an automatically targeting MG
Emergency Teleport - Teleports you back to the Bulwark Box but it's unstable and will create an explosion at your original position
Mind Control Gas - Units that enter the gas will join your team! That's good! But the gas is fatal and the units die at the end of the wave.... That's bad.

UNIQUE LOOT:

Loot Drone - Find the purple drone box to reveal all the loot on the map
Cash Money - Finding the pile of cash gives you points based on the kill points multiplier (default 5000).
Satellite Dish - Unlocks the Support Menu at the Bulwark Box and rewards you with Points! One will spawn each wave until found.
Spin Box - Definitely not a ripoff of another Zombie game... If you find the box you can spin it for random weapons, for a price of course.

OTHER STUFF:

Medkits are Extra Lives - If you have a Medkit on you, you will get back up if you get knocked unconscious. This will consume the Medkit (doesn't work if executed). So don't be afraid to play solo with no one to revive you! If you place 15 FAKs in the Bulwark Box they will be converted into a Medikit.

Single player - Currently optimized for Dedicated Servers but works in Local Multiplayer. Just host a LAN Multiplayer session to play single player.

MAPS - We have official versions for the Vanilla maps (Links above) but for modded maps you can change the map, though ARMA makes it difficult to do. I've made a video on how to do it which can be found here: https://www.youtube.com/watch?v=TGO9gPLBUyo

Fully Heal Yourself at Bulwark - For 800 points you can fully restore your health from the scroll menu at the Bulwark Box.

We highly recommend that you use the Enhanced Movement mod. It's not at all necessary to play the mission but it really makes things more fun as you can jump through windows and over fences to avoid enemies or get to loot!

Modifying the mission and reuploading to Workshop:
Feel free to modify this mission and upload your changes to the Workshop but we ask that you give credit to the original authors (Hilltop & Omnomious) and provide a link back to this page. We also do plan to continue development on this mission!

Link to Mission File on GitHub:
https://github.com/Omnomios/DynamicBulwarks/releases

BUGS:

This mission has been far more successful than we could have imagined! We're working hard to squash bugs asap. More info on known bugs can be found on our GitHub and all feedback on bugs, enjoyment, suggestions, and side effects of experimental stimpacks is welcome! To make our lives easier, please submit bugs, etc here: https://github.com/Omnomios/DynamicBulwarks/issues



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
