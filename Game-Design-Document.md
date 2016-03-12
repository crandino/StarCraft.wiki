# Game Design Document

http://wiki.teamliquid.net/starcraft/Portal:Beginners

### Index

1. [Overview](https://github.com/crandino/StarCraft/wiki/Overview)
2. [Brief description](https://github.com/crandino/StarCraft/wiki/Brief-description)
3. [Objectives](https://github.com/crandino/StarCraft/wiki/Objectives)
4. [Cycle of game](https://github.com/crandino/StarCraft/wiki/Cycle-of-game)  
   4.1 [Resources management](https://github.com/crandino/StarCraft/wiki/Resources-management)  
   4.2 [Construction and training](https://github.com/crandino/StarCraft/wiki/Construction-and-training)   
5. [Terran](https://github.com/crandino/StarCraft/wiki/Terran) (Race we'll do)      
   5.1 [Buildings](https://github.com/crandino/StarCraft/wiki/Buildings)    
   5.1 [Units](https://github.com/crandino/StarCraft/wiki/Game-Design-Document#units)  
6. [Map](https://github.com/crandino/StarCraft/wiki/Map)   
   6.1 [Logic](https://github.com/crandino/StarCraft/wiki/Logic)   
   6.2 [Drawing](https://github.com/crandino/StarCraft/wiki/Drawing)     
7. [Pathfinding](https://github.com/crandino/StarCraft/wiki/Pathfinding)
8. [User interface](https://github.com/crandino/StarCraft/wiki/User interface) (UI)
9. [New features](https://github.com/crandino/StarCraft/wiki/New features)

### Game pilars
### Narrative Structure
### Gameplay features
### Units
Introduction:
#####Terran
#####Ground Units:
######Marines
The marine is the most versatile tier 1 unit in the game. Compared to the zealot and the zergling, the marine is medium cost, it is the only one with a ranged attack, and can even hit both ground and air units. They do normal damage, making them useful against all types of armor, and are even more effective in large numbers. Steampacks further increase their effectiveness by greatly increasing their movement speed and reducing their cooldown to almost nothing, at the cost of 10 hit points, enabling marines able to dish out a surprisingly large amount of damage before being killed.

Properties:
![Marines](http://i.imgur.com/M00GWlg.jpg)

######Firebat
Firebats are "armored assault troopers" and are often attached to provide support for marine squads.They are typically armed with dual arm-mounted flame throwers and wear heat-resistant fireproof armor similar to those used by marines, although heavier.

The firebat's attack is optimized against groups of small-sized units, as it deals concussive splash damage. Also, they are most useful in the early game, as all of the base units for the three races are small. Supported by medics, firebats can stand up to zealots despite the large difference in health between them. With stims and medics, firebats can easily defeat swarms of zerglings. Unlike marines, firebats cannot attack air targets.

Properties:
![Firebat](http://i.imgur.com/PiUIzKy.jpg)


######Medic
Marines and firebats may make more liberal use of stimpacks when supported by medics; the increased firepower may be sustained so long as the medics have energy remaining to heal. Medics may also heal protoss and zerg biological units. 

Properties:
![Medic](http://i.imgur.com/MIWpDE5.jpg)

######Ghost
The ghost is a support unit. Its attack and vitality are unremarkable for its cost. Its weapon deals concussive damage, which makes it ineffective against large units (e.g siege tanks and ultralisks) unless massed, which is usually unfeasible due to its high tech position, cost and build time. Ghosts are a poor choice for large-scale combat due to their expensive cost and fragility to many attacks and spells such as spawn broodling, psionic storm and irradiation. Ghosts are also fairly slow which leaves them vulnerable to units like vultures and mutalisks. Defensively, dark templar make good counters against ghosts, especially when they attempt to use the nuclear missile ability.

Properties:
![Ghost](http://i.imgur.com/CWb3ULF.jpg)

######Tank
In tank mode the siege tank is decent against large ground units and in groups, certainly capable of dealing with medium and small units with ease. Arguably, it's still not as efficient as a group of marines, especially if a force is being moved by dropship (which can carry 2 tanks or 8 marines).

The siege tank is most useful in siege mode, fusing a powerful attack with the longest range of any ground unit in the game. In addition to supporting bunkers and defenses, two or more groups of tanks may advance using bounding overwatch; a group in siege mode covers the other group in tank-mode as they move forward to establish another fire base, from which the second group covers the advance of the first. The tank's siege mode range is greater than its sight range; supporting a tank with spotters is useful.

Properties:
![Tank](http://i.imgur.com/T8rhtEz.jpg)

######Goliath
Goliaths are constructed out of neosteel.Their armor renders them quite resilient to fragmentation grenades and even small arms fire, though their cockpits are vulnerable to missiles.Their fronts are protected by a plexishield.Twin speakers are equipped on the walker and it can be equipped with external audio pickups.

With reverse-jointed legs,the twelve-foot tall goliath features all-terrain maneuverability.To control a goliath, the pilot straps themselves into a "cradle" which enables the goliath to mimic their movements by passing instructions through the onboard computer. The process takes practice to get used to it.

The goliath features a computer-based heavy weapons system.It possesses multi-lock targeting abilities, and its Ares-class locator system allows for increased firing range.It is equally adept at providing both ground level and anti-air support.Goliath armament consists of twin anti-armor 30mm smoothbore autocannons on the arms which fire explosive shells and Hellfire-AA scatter missiles.As such, while goliaths are primarily used against aerial targets, they still pose a great threat to infantry.

Properties:
![Goliath](http://i.imgur.com/eTGHKS1.jpg)


#####Air Units:
######Valkyrie
Equipped for both atmospheric and space flight, a Valkyrie can take substantial punishment from enemy fire before suffering any core systems failures.

Valkyries are equipped for ship-to-ship combat. To this end, they employ H.A.L.O. (short for High Altitude Long Operating) cluster rockets, firing the missiles in volleys of multiple projectiles, impacting with a large area of effect. The dispersal radius of its targeting system is designed to achieve maximum damage to not only its intended target, but also adjacent targets within the blast area.

In addition to its combat role, Valkyries also function as aerial transport. Up to thirty individuals can be seated in its rear section, in addition to the craft's pilot and co-pilot. Due to its VTOL abilities, deployment and extraction are carried out quickly and efficiently.The rate of fire overcomes the weakness of the damage type against small- and medium-sized targets. However, since target armor affects each rocket individually, high armor units such as battlecruisers and carriers are particularly resistant to the Valkyrie. Valkyries are best used against tightly packed groups of low armor targets.

Properties:
![Valkyrie](http://i.imgur.com/sVHvO2o.jpg)

######Wraith
Wraiths primarily use missiles for their air/space attacks but can also use lasers for air/space targets. Against ground targets however, their lasers lack punch. Their armor provides little protection to the craft.The Wraith is best against large-sized air targets.
The ground attack and cloak make Wraiths useful for harassing the workers of poorly defended expansions. They're also useful for picking out lone units scouting before the opposition can react.  Wraiths, however, have a weak ground attack, are fairly fragile against most units, and easily damaged. While this is compensated with the cloaking ability, Wraiths are not very massable due to their cost.

Properties:
![Wraith](http://i.imgur.com/qcsFa3q.jpg)


#####Zerg
#####Ground Units:
######Zerling
The zergling is the least durable basic troop unit. This is offset by inexpensive production, and high movement and attack rate. The zergling is useful throughout the game; it may be used for early game rushes, then as support for more powerful units in the late game (eg. ultraling).

Zerglings should be used in swarms. This is especially important as the game progresses and attacks and abilities inflicting splash or AoE damage become more common. Surround and attack individual enemy units with multiple zerglings at once for quick kills.

Properties:
![Zerling](http://i.imgur.com/3IcsMWi.jpg)

######Hydra
Hydralisks have a single ranged attack, unlike in the cinematic where they may melee attack. They are the only zerg ground unit able to hit air targets, making them one of the most important zerg units in the whole game. Hydralisk dens are required to spawn them from larvae.

Hydralisks are cheap enough to be mass produced in a short period of time. Although hydralisks can deal huge damage in large groups, there are numerous counters; terrans benefit from large numbers of siege tanks, and marines paired with medics.

Properties:
![Hydra](http://i.imgur.com/aRyinYi.jpg)

######Lurker
Evolved from the hydralisk, lurkers are powerful anti-ground ambushers.They serve as defense warriors for hive clusters and outlying zerg colonies.Lurkers emit waves of super-dense spines against their enemies, having a full width of damage of ten meters.However, lurkers must actually burrow underground to release these subterranean attacks. Any warriors on the surface who are caught by these spines are instantly impaled. 

These spines themselves are capable of tearing into flesh, steel, and even reinforced armor plating.The spines can even be directed downward into open spaces, provided the lurker is underground.As such, even a handful of lurkers can turn an inoccuous chokepoint into a nightmare.The only weakness of the lurker is that it is virtually defenseless while above ground.

Properties:
![Lurker](http://i.imgur.com/eWU0w1V.jpg)

######Ultralisk
The ultralisk's attack is hardly impressive for its cost and high tier. Its main advantage is durability, staying power and fear. The ultralisk may lead an attack and draw the first volleys of defensive fire allowing more of the lesser zerg units to survive and close to attack. Its relatively slow speed requires some planning to get it to the front rank before the attack. Ultralisk is large footprint may hinder it and its allies at choke points in addition to making it difficult to re-position once caught in a melee.

Properties:
![Ultralisk](http://i.imgur.com/oJPKLJl.jpg)

#####Ground Units:
######Mutalisk
The mutalisk's attack strikes three targets in succession, dealing 9 damage to the first, 3 to the second, and 1 to the last. Unlike many other air units, the mutalisk is small with light-type armor, making it more resistant to explosive damage, a common damage type found on anti-air units like dragoons and goliath. The mutalisk deals normal damage and is only affected by the armor of the target. Compared to the Wraith and scout, the mutalisk's attack is weaker and more easily affected by armor.

Large groups of mutalisks tend to clump together making them ideal targets for attacks or abilities dealing area of effect or splash damage. Mutalisks are fast, but accelerate slowly making it harder to escape.

Properties:
![Mutalisk](http://i.imgur.com/2BIa2oI.jpg)

Return to [Index](https://github.com/crandino/StarCraft/wiki/Game-Design-Document#game-design-document)

### Buildings

### Map
**_NOTE: THE MAP CAN CHANGE DURING THE DEVELOPMENT_**
#####Map specifications
Map dimensions: 192x192

Terrain Tileset: Jungle world

Terrain Tiles size: 32x32

![IMAGE OF THE MAP](http://i.imgur.com/vhL9Zcz.jpg)

#####Map description
![IMAGE OF THE MAP-WAVES LAYER](http://i.imgur.com/GYYxAx5.jpg)

In this map we defend a Terran base in the center of the map. The reason behind this is that we want it to keep the map balanced. The base has highground areas to defend the entrances. Water sections are designed to not allow zerg units get to the base and force them to go through one of the entrances. Initially the base has a command center, the comsat scanner and one barrack. The way how the enemy can attack will be from the north, south-east and south-west side of the map.
######Entrances
![IMAGE OF THE MAP-ENTRANCES LAYER](http://i.imgur.com/QqF4tmh.jpg)

### ----Translated^


North entry is larger than the other two because we want to enrich the gameplay. The player must elaborate a better strategy to cover this large area of his base. The south- west and south-east area are small entrances to the base that come from mountainous areas of medium size. This areas are smaller because we want areas that the player can elaborate a faster strategy than the used in the north entrance. With the elevated areas, the player can defend this entrances more efficiently.
######Bomb spots
![IMAGE OF THE MAP-BOMB SPOT LAYER](http://i.imgur.com/8y7JHlP.jpg)

There are 16 spots where the bomb can be:
* 3 in the south-west area
* 4 in the south-east area
* 9 in the north area

These spots are on the ends of the map to force the player to explore the area with his Ghost unit. The placement of the spots are strategically designed so that the player can use the environment in order to prepare an optimal strategy for bomb activation.

######Tiles used
* Jungle Tileset 

  **[LINK](http://i.imgur.com/tl8ZoSc.jpg)**
* Other
 * Terran Flag Beacon

   ![IMAGE TERRAN FLAG](http://i.imgur.com/w6sEpD4.png)
   
     Sprite size: 96x64

     Used to mark the defense position when the bomb is found.
 

***