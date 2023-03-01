# **Core Gameplay Loop**
Kill enemies ---> Find clues ---> Solve puzzles ---> Find a new weapon ---> Face the boss ---> Repeat
 
# **Gameplay Mechanics**
* Walk
* Run
* Interaction-Inspect/Take
* Aim
* Shoot
* Equip/Unequip (Inventory)
* Use (Inventory)
* ~~Inspect (Inventory)~~

# **Controls**
![Controls](https://user-images.githubusercontent.com/69505363/213844451-c408f11d-fa52-4a6f-9c23-4f27e1c827f6.png)

# **Inventory Screen**
* Clicking the "Z" button (O for the controller) opens the inventory
* The inventory screen contains the status of the player (health). The player has 3 different health status (Good, Okay, Bad) based on the status avatar's background color has to change (Green, Yellow, Red).
* The inventory screen contains the Map. (If the player doesn't have the map yet It has to indicates that the player hasn't acquired the info of the map yet).
* The inventory screen has two panels that can interact with. The files and the inventory panels. The player can navigate between this two options. When the player has select one panel the navigation is locked to that panel spesifcly (for example if the player is clicks the inventory panel, the player is starts to navigate in the inventory panel only.).
* The player can click the any item in the inventory panel to interaction. Clicking the "C" button (X for the controller) opens the interactions for the selected item. The interactions being use, equip, unequip. The mini images in the panel has the equiped indicator for currently equipped item. Also for the stackablşe items the mini images has the number that indicates the amount of stack.

* Life Saviour how to repair? How to indicate? Will it be always equipped mark or is it better to make a new panel spesifily for it?
* The player can navigate both horizontal and vertical in the inventory panel but can only move horizontal in the files panel.


## **Current Objective**
One sentence regarding the current objective, a task, that is saying what the player has to do next
The writer has to define these objectives

## **Status**
Status has to change based on the character's HP
* 100-80 Good
* 79-50 Okay
* 49-10 Bad
* 9-1 Critical

# **Weaponary**
## **Combat**
* Player has to equip weapons via inventory
* Combat Knife automatically activates (kills the enemy or stuns the boss) when the player reaches the critical health point.
* Holding the "X" button (R1 for the controller) changes Cass's state to attack and aims for the closest enemy (if there's no enemy just towards the direction that currently looking through) (pressing "F" (L1 for the controller) is changing the target if there's any other)
* While Cass is in an attack state pressing the "C" button (X for the controller) fires the equipped item
* While Cass is in an attack state pressing the "Z" button (O for the controller) reloads the equipped gun

## **Weapons**
### **Combat Knife**
![image (3)](https://user-images.githubusercontent.com/69505363/215360513-f34d4be0-6e40-4497-98b3-29f7a34e9f9c.png)

**Fictional Name:** D. Marquez Combat Knife Jet-9

**Real-life counterpart (for artist reference):**  GERBER MARK II FIXED BLADE KNIFE

**Basic Idea:** A killing knife, also known as a combat knife or fighting knife, is a specialized type of knife that is designed for use in close-quarters combat and self-defense. These knives are typically characterized by their sharp, double-edged blades, which are meant for penetration and cutting. They also have sturdy and durable construction, with a handle that is designed to provide a secure grip, even in wet or slippery conditions.

--- **Ammunition**

* No ammo (can't use if it has to be repaired)
* Can be used up to 2 times (then turns into a broken knife and has to repair)

--- **Damage**

* Basic Damage 20
* Can use automatically only in the dying status (When the player's health reaches 0) and kills the attacking enemy immediately (if it’s a boss stun)

--- **Behaviour**

* Holding "X" ("R1") will change Cass's position to attack.
* Pressing "C" ("X") will swing the combat knife. 
* Holding "C" ("X") will swing the combat knife continuously.
* If the player press "C" ("X") at the correct time rather than holding it. It will attack faster. (if the animation is 3 seconds while holding and pressing the button at the correct times (you can call it an animation cancel) it will reduce it to 2.5 sec (numbers are given just for the example))

 
### **Basic Pistol**
![image (4)](https://user-images.githubusercontent.com/69505363/215360575-018cb137-ee82-4022-a792-5b6e044e052d.png)

**Fictional Name:** T-9 Aprodhite P-026

**Real Life Counterpart (for artist reference):** SIG Sauer P226 (Germany/Switzerland)
     
**Basic notes:** A pistol, also known as a handgun, is a type of firearm that is designed to be held and operated with one hand. It typically has a shorter barrel and a smaller overall size compared to other types of firearms such as rifles and shotguns. Pistols are commonly used for self-defense and as a secondary weapon in military and law enforcement operations.

--- **Ammunition**

* Holding 12/36
* Ammo Pack 12

--- **Damage**

* Basic Damage 34

--- **Behaviour**

* Holding "X" ("R1") will change Cass's position to attack.
* Pressing "C" ("X") will fire the pistol. 
* Holding "C" ("X") will keep firing the pistol continuously.
* If the player press "C" ("X") at the correct time rather than holding it. It will attack faster. (if the animation is 3 seconds while holding and pressing the button at the correct times (you can call it an animation cancel) it will reduce it to 2.5 sec (numbers are given just for the example))
 
### **Shotgun**
![image (1)](https://user-images.githubusercontent.com/69505363/215360713-c4c47b9c-1a3d-49b0-894e-e09a6b5c4e42.png)

**Fictional name:** Aki-Aka Series Z - 780 (12 Gauge- Pump Action)

**Real life counterpart(for artist reference):** Mossberg 590 shotgun 12 gauge (see the image below)

**Basic Idea:** A shotgun is a type of firearm that is designed to fire multiple small projectiles, known as pellets or shots, at once. The projectiles are housed in a shell, which is inserted into the chamber of the shotgun before being fired. The shot spreads out as it travels through the barrel of the shotgun, making it an effective weapon for close-range engagements.

--- **Ammunition**

* 8/24 (consume 2)
* Ammo Pack 8

--- **Damage**

* Basic Damage 60x2 (2 projectile)

--- **Weakness**

* Closer range compared to the other guns.
* Slower reload time compared to the other guns.

--- **Behaviour**

* Holding "X" ("R1") will change Cass's position to attack.
* Pressing "C" ("X") will fire the shotgun. 
* Holding "C" ("X") will keep firing the shotgun continuously.
* If the player press "C" ("X") at the correct time rather than holding it. It will attack faster. (if the animation is 3 seconds while holding and pressing the button at the correct times (you can call it an animation cancel) it will reduce it to 2.5 sec (numbers are given just for the example))
 
### **Submachine Gun**
![image](https://user-images.githubusercontent.com/69505363/215360725-ba314b6a-4b5b-4b3f-a1fe-96776da2e3f2.png)

**Fictional Name:** Dame Tusad MT sub-90

**Real-life counterpart (for artist reference):** MP40 submachine gun

**Basic Idea:** A submachine gun, often shortened to SMG, is a type of firearm that typically fires smaller caliber rounds at a high rate of fire. They are designed for close-range engagements, with a compact size and a high magazine capacity.

--- **Ammunition**

* 40/120
* Ammo Pack 40

--- **Damage**

* Basic Damage 5

--- **Weakness**

* Closer range compared to the basic pistol.

--- **Strengths**

* Fast reload time compared to the other guns.

--- **Behaviour**

* Holding "X" ("R1") will change Cass's position to attack.
* Pressing "C" ("X") will fire the submachine gun. 
* Holding "C" ("X") will keep firing the submachine gun continuously.
 
### **Flamethrower**
![image (2)](https://user-images.githubusercontent.com/69505363/215360731-688043d7-d0f7-4d1b-b9b2-0f754150516a.png)

**Fictional Name:** U Sam 1591

**Real life counterpart (for artist reference):** M2-2 flamethrower

**Basic Idea:** A flamethrower is a type of weapon that projects a stream of fire at a target. It typically consists of a pressurized tank that holds a flammable liquid, such as gasoline or napalm, and a nozzle that sprays the liquid out in the form of a flame. The flame can be ignited by an electric spark or a pilot light.

--- **Ammunition**

* 100/100 (consume 10 per second)
* Ammo Pack 1 Gas Tube (contains 100)

--- **Damage**

* Basic Damage 10 x 1.5per second

--- **Weakness**

* 2-second delay after pressing the fire button

--- **Strengths**

* Group Damage
* Burning status (deals damage -2/10second)

--- **Behaviour**

* Holding "X" ("R1") will change Cass's position to attack.
* Holding "C" ("X") will keep firing the flamethrower continuously.
* Flamethrower has an open bolt delay.
* Flamethrower creates a burning status. 
 
### **Rocket Launcher**

A rocket launcher is a type of weapon that fires a rocket-propelled projectile, typically in the form of a missile or grenade. It consists of a launcher tube, a trigger mechanism, and a sighting system. The projectile is inserted into the launcher and fired using a trigger, which initiates the rocket propulsion.

--- **Ammunition**

* 2/4
* Missile pack 1 (contains 2)

--- **Damage**

* Basic Damage 400
* Area Damage

--- **Weakness**

* Slowest reload time

--- **Behaviour**

* Holding "X" ("R1") will change Cass's position to attack.
* Pressing "C" ("X") will fire the rocket.
* Rocket launcher has area damage.

# **Enemies**
(These behaviors will adjust regarding how many times we encounter the hunter and also the encounter locations)

## **The Hunter**  
(These behaviors are written before we have the encounters based on the story. So it may need changes after the outline)
### **Movement** 
* **Walking**: _The Hunter_ is able to "walk". "Walk" animation often use for patroling (when he is not alarmed, triggered).
* **Running**: _The Hunter_ is able to "run". "Run" animation often use for getting closer to _Cass_ to attack.
### **Stab Blade** 
* _The Hunter_ will run through _Cass_ until he catches her and he will try to "stab the blade" to _Cass_. If the player is standing still _The Hunter_ will keep "stabbing the blade". If the player runs away _The Hunter_ will cast a "mask animation" and then he will start "acid projectile". (If _The Hunter_'s health goes below %50 without the "stabbing blade" then he will skip the stab blade and will start "acid projectile".)
### **Acid Projectile** 
* After the "stab blade" attempt, If _Cass_ is far from _The Hunter_, he will send an "acid projectile" through the point where _Cass_ stands (the projectile will not hit _Cass_ but it will hit the ground). When it touches the ground the portion of the ground will turn into an acid (it will be a circle acid I'm not sure if it has to be modeled or not.)

* To cast this "acid projectile", _The Hunter_ has to stand still (based on the balancing and adjustments it may be a rapid cannon will consider this later on.)
## **The Thing**

### **Movement** 
### **Bite**
### **Claw**
### **Swing, Whipping Tongue**

## **The Parasites**

### **Movement** 

## **The Infected**

### **Movement** 
### **Claw**
### **Charging Bull**
### **Bite**


## **The Mutant Dog**

### **Movement** 
### **Jump&Bite**