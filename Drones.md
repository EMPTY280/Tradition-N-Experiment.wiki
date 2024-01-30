# Combat Drones
## Priority Drone

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/beb26d9c-a462-4265-a39e-85636790b9fc)

> "An advanced Drone that prioritizes to attack the enemy key systems. It will ignore fully destroyed systems."  <br><br>
Priority: Shields > Engines > Weapons > Random  


Price 90 / Rarity 4  
|Power|Speed|Damage|Breach Chance|
|----|-|-|-|
|3|25|1|10%|

|Targets specific systems in order : Shields > Engines > Weapons > Random Rooms|
|-|

|ID|TNE_DRONE_PRIORITY|
|-|-|

<br>

## Lock-on Drone [Shields]

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/9a84fff2-24ac-442c-80ba-adbed7c16aa8)

> "[Current Target: Shields] A drone that focuses to attack the designated systems. If the target is completely destroyed, it will attack a random rooms."  <br>

Price 90 / Rarity 4  
|Power|Speed|Damage|Shield Piercing|Fire Chance|
|----|-|-|-|-|
|3|18|1|1|10%|

|Can set target system at toggle menu|
|-|

|ID|-|
|-|-|
|TNE_DRONE_LOCKON_SHIELD|TNE_DRONE_LOCKON_ENGINE|
|TNE_DRONE_LOCKON_OXYGEN|TNE_DRONE_LOCKON_WEAPON|
|TNE_DRONE_LOCKON_DRONE|TNE_DRONE_LOCKON_MEDBAY|
|TNE_DRONE_LOCKON_PILOT|TNE_DRONE_LOCKON_SENSOR|
|TNE_DRONE_LOCKON_DOOR|TNE_DRONE_LOCKON_TELEPORTER|
|TNE_DRONE_LOCKON_CLOAK|TNE_DRONE_LOCKON_ARTILLERY|
|TNE_DRONE_LOCKON_BATTERY|TNE_DRONE_LOCKON_CLONE|
|TNE_DRONE_LOCKON_MIND|TNE_DRONE_LOCKON_HACKING|
|TNE_DRONE_LOCKON_TEMPORAL|-|

<br>

# Defense Drones
## Active Shield Overcharger

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/4377fa8d-305a-457a-bb4e-b12499e26fa5)

> "An active Defense Drone which can charge Energy Shields when it detects hostile shots."  <br><br>
Reload: 1500 MS

Price 80 / Rarity 4  
|Power|Target|Speed|
|----|-|-|
|3|All Projectiles|15|

|Charges Energy Shield on detecting enemy shots|
|-|

|ID|TNE_DRONE_ACTIVE_OVERCHARGER|
|-|-|

<br>

# Crew Drones
## Twin Battle Drone

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/6b9627db-97c0-46d1-b8d0-4bdd29bd6a63)


> "A special battle drone that additionally deploys temporary drone on board. temp drone does not require power, but cannot have benefits of drone upgrades."  <br><br>
-135 HP, 1.1x combat damage  
-0.7x movement speed  
-Cannot heal  
-Temp drone lifetime: 30 seconds


Price 70 / Rarity 3  
|Power|
|----|
|3|

|ID|TNE_TWINDRONE|
|-|-|

<br>

## Swarm Drone Pod

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/e1294473-aeac-46ac-89e0-021d79ddb6cd)

> "A boarding-pod modified for drones. breaches into the enemy ship and releases 3 small combat drones. Drone Pod only requires power until they hit the enemy ship."  <br><br>
-Very slow flight speed  
-70 HP, 2x movement speed  
-2x combat damage, 2x sabotage speed  
-Drone lifetime: 20 seconds  

Price 85 / Rarity 4  
|Power|
|----|
|3|

|ID|TNE_DRONEPOD|
|-|-|

<br>

## Peace Drone [Anti-Pers / Boarding]

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/abbb6cc6-7309-44b0-bda4-e9c85816cbc9)

> "A Drone created by Zoltan Pacifists. It emits particular electromagnetic waves that make every crew in room unable to fight, sabotage, and use abilities. Drones are immune to this effect."  <br><br>
-125 HP, 0.4x movement speed  
-Cannot fight and sabotage  
-Cannot destroy locked door  
-Neutralizes crews in room for 7 seconds every 10 seconds  

Price 40 / Rarity 4  
|Power|
|----|
|1|

|ID|TNE_PEACEDRONE_DEFEND|TNE_PEACEDRONE_BOARDER|
|-|-|-|

<br>

## Exothermic Breacher  

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/13cd0f2c-fbd3-4be0-8d86-1ad635c21527)

> "A Drone loaded with thermite explosives. it periodically combusts itself, making mayhem on enemy ship."  <br><br>
-200 HP, Immune to fire damage  
-Cannot fight and sabotage  
-0.6x movement speed, destroys locked doors at 5.0x speed.  
-Explodes every 8 seconds; lose 40 HP, do 1 hull and system damage, and set fire  
-When unpowered, it will be vulnerable to defuse so takes 10x combat damage  

Price 70 / Rarity 4  
|Power|
|----|
|3|

|ID|TNE_EXOBREACHER|
|-|-|

<br>

- Exothermic Breacher†  

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/13cd0f2c-fbd3-4be0-8d86-1ad635c21527)

> "A Drone loaded with thermite explosives. it periodically combusts itself, making mayhem on enemy ship."  <br><br>
-200 HP, Immune to fire damage  
-Cannot fight and sabotage  
-0.6x movement speed, destroys locked doors at 5.0x speed.  
-Explodes every 8 seconds; lose 40 HP, do 1 hull and system damage, and set fire  
-When unpowered, it will be vulnerable to defuse so takes 10x combat damage  

Price 70 / Rarity 0  
|Power|
|----|
|2|

|ID|TNE_EXOBREACHER_LOWPOWER|
|-|-|

<br>

## Vent Drone [Anti-Pers / Boarding]  

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/74d72c73-7b72-480f-b610-657bcdc11ff8)

> "This drone is equipped with Shell's gas tech. It absorbs oxygen in located room and then releases toxic gas."  <br><br>
-160 HP, 0.6x movement speed  
-Cannot fight and sabotage, destroys locked doors at 50% speed.  
-Absorbs oxygen and releases gas to do 3 damage per sec to enemies in room  
-Drones and the following species will be immune to the gas:  
Shells, Lanius, Ghosts, Vampweeds.  

Price 55 / Rarity 3  
|Power|
|----|
|2|

|ID|TNE_VENTDRONE_DEFEND|TNE_VENTDRONE_BOARDER|
|-|-|-|

<br>

## Discharge Drone  

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/9715f26f-78d0-496d-bf0d-ba35930d74d5)

> "This drone drains power from located system. Contains self-cloaking module."  <br><br>
-30 HP  
-1.5x movement speed, phase through doors  
-Cannot fight and sabotage  
-Drains 2 power bar from enemy system [cannot limit Piloting]  
-Cloaks while powered to avoid being targeted by crew.  
-Evades anti-drone shots  

Price 75 / Rarity 4  
|Power|
|----|
|3|

|ID|TNE_DISCHARGEDRONE|
|-|-|

<br>

## The Shipwrecker  

![image](https://github.com/EMPTY280/Tradition-N-Experiment/assets/124433289/c350dd87-b261-43a2-85f1-935df9fa7985)

> "An extremely destructive heavy explosive. It is controlled by drone system. and will start timer on boarding. on timeout, it will make HUGE explosion, shattering the enemy ship into pieces."  <br><br>
-120 seconds timer, will be only activated while powered  
-On timeout: does 999 hull damage  
-Cannot do anything, but indestructible.  
-Evades anti-drone shots, Avoids being targeted by crew  

Price 100 / Rarity 5  
|Power|
|----|
|3|

|ID|TNE_SHIPWRECKER|
|-|-|

<br>