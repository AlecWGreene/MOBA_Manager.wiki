# Theme and Graphics

Using Greek and Roman myths, the need for proprietary character content is minimal. Agents can control characters modeled after gods/heroes/etc while minions, jungle camps, and epic monsters can be modeled after mythical beasts. 

## Content
Towers: Guard Tower
Minions: Hoplites, Archer, Myrmidon, Cyclops
Characters: Gods and Heroes

# Combat system

## Combat design
Split types of damage into 2 categories: Physical, Magic. 

In general, most combat interactions will follow the lifecycle:
* **Check Availability**: Compare resource cost, cooldown, targets, preconditions, etc
* **Cast:** Ability has begun activation
* **Execution:** Execute ability actions
  * **Hitbox Trace:** Spawns an invisible object to compare collisions against and apply effects
  * **Move Character:** Dashes/Teleports etc
  * **Apply Effects:** Modify attributes and interact with current actions/effects

Characters will be able to apply damage, reduce damage through resistances, and have shields. Character inventory will be capped at 4, with a free vision item. Characters get 1 utility spell to use regardless of character choice.

Character Attributes:
* Base
  * Health _[0,inf]_
  * MaxHealth _[0,inf]_
  * Resource _[0,inf]_
  * MaxResource _[0,inf]_
  * BaseSize
  * Size _[0,inf]_
  * MoveSpeed _[0,inf]_
* Survivability  
  * PhysicalResistance _[0,inf]_
  * MagicResistance _[0,inf]_
  * Tenacity _[0,inf]_
  * Shield _[0,inf]_
  * HealMultiplier _[0,inf]_
  * DamageMultiplier _[0,inf]_
* Physical Attacks
  * PhysicalDamage _[0,inf]_
  * AttackSpeed _[0,inf]_
  * AttackRange _[0,inf]_ 
* Abilities
  * CooldownReduction _[0,MAX_COOLDOWNREDUCTION]_
  * 

# Non-Committed Design Features

* Character Setup
  * Major/Minor runes
  * Attributes for critical strikes  