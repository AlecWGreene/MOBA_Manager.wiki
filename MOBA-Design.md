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

## Character Attributes
* Base
  * Health _[0,inf]_
  * HealthRegen _[0,inf]_
  * MaxHealth _[0,inf]_
  * Resource _[0,inf]_
  * ResourceRegen _[0,inf]_
  * MaxResource _[0,inf]_
  * BaseSize
  * Size _[0,inf]_
  * MoveSpeed _[0,inf]_
* Survivability  
  * PhysicalResistance _[0,inf]_
  * MagicResistance _[0,inf]_
  * Tenacity _[0,1]_
  * Shield _[0,inf]_
  * HealMultiplier _[0,inf]_
  * DamageMultiplier _[0,inf]_
* Physical Attacks
  * PhysicalDamage _[0,inf]_
  * PhysicalPenetration _[0,inf]_
  * AttackSpeed _[0,MAX_AttackSpeed]_
  * AttackRange _[0,inf]_ 
  * Lifesteal _[0,inf]_
* Abilities
  * CooldownReduction _[0,MAX_CooldownReduction]_
  * MagicDamage _[0,inf]_
  * MagicPenetration _[0,inf]_
  * MagicVamp _[0,inf]_

## Character Outline

### Visuals
To keep rendering simple and fast but communicative, expressive sprites and explicit graphics are possible but not favorable. Ideally, the game will look more like the minimap of a moba, so characters might be represented by static portraits with a directional arrow for facing direction, level indicator, and health/resource bars. 

### Character Features
#### Abilities
Each character will 3 skills; 2 combat skills and an ultimate. The basic attack will be setup as an ability of its own, as will the blessing ability. Characters will move by selecting a location, instantly rotating towards it, then proceeding to move in that direction.

**Blessing Abilities:** Smite (Zeus), Teleport (Hades), Heal (Poseidon)

# Non-Committed Design Features

* Character Setup
  * Major/Minor runes
  * Attributes for critical strikes  