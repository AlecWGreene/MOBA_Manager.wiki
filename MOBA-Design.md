# Theme and Graphics

Using Greek and Roman myths, the need for proprietary character content is minimal. Agents can control characters modeled after gods/heroes/etc while minions, jungle camps, and epic monsters can be modeled after mythical beasts. 

## Content
Towers: Guard Tower
Minions: Hoplites, Archer, Myrmidon, Cyclops
Characters: Gods and Heroes

# Combat system

## Combat design
Split types of damage into 3 categories: Physical, Magic. 

In general, most combat interactions will follow the lifecycle:
* **Check Availability**: Compare resource cost, cooldown, targets, preconditions, etc
* **Cast:** Ability has begun activation
* **Execution:** Execute ability actions
  * **Hitbox Trace:** Spawns an invisible object to compare collisions against and apply effects
  * **Move Character:** Dashes/Teleports etc
  * **Apply Effects:** Modify attributes and interact with current actions/effects