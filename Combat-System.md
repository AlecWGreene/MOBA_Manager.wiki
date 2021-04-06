# Overview
The goal of this system will be to transfer the common gameplay model of the MOBA to a Data-Oriented design. It will seek to adapt the features of MOBAs like Smite and League of Legends to a framework similar to Epic Game's GameplayAbilitySystem. The detail to this system is important, because although the focus of this project is on the AI design, offering a complex and nuanced game for the agents to "solve" is critical.


To translate common Object Oriented Programming principles to Data Oriented Programming, we will use the Def-Spec-Handle paradigm.

**Def:** Represents the information necessary to create or instantiate an object.  
**Spec:** Represents a set of values to be used to instantiate a Def into a handle.  
**Handle:** Represents an instantiated Def. Usually indexed by an integer, handles will allow different subsystems to modify the same object by requesting the data container directly.  

Consider the following example

```CS
// Represent things that are persistent across instantiations
struct WeaponDef
{
    string name;
    float goldCost;
    float damage;
    float durability;
}

// Represents an instance of a weapon
struct WeaponSpec
{
    WeaponDef def;
    float degradation;
    int handle;
}

// Wrapper for the spec handle to allow polymorphism
struct WeaponHandle
{
    int value;
}
```

Similar to the GAS framework from Unreal Engine, the system will be designed to modify attributes through effects applied by abilities. This framework can be simplified by removing replication logic, specialized by focusing on abilities that are casted from specific characters, and optimized by translating the architecture to ECS.

Thus, we will define 

## Abilities
* Tag
  * Id: int
  * Name: string
* TagSet
  * Members: Map\<Tag, int\>
---------------------------------------------
* CombatAttribute
  * Def
    * Name: string
    * IdTag: Tag
    * LowerBound: float
    * UpperBound: float
    * IncreasePerLevel: float
    * InitialValue: float
  * Spec
    * SpecHandle: int
    * BaseValue: float
    * CurrentValue: float
* CombatAttributeModifier
  * Def
    * TargetAttribute: Tag
    * RequiredAttributes: List\<Tag\>
  * Spec
    * RequiredAttributes: List\<Tag\>
    * CapturedAttributes: Map\<Tag, float\>
    * CaptureAttributes(CombatAttributeSet): void
    * CalculateMagnitude(): float
---------------------------------------------
* CombatEffectContext
    * Instigator: Character
    * Target: Character
    * SourceLocation: float3
    * TargetLocation: float3
    * SourceAbility: CombatAbilityHandle
    * Spec: CombatEffectSpec
    * Magnitude: float
* CombatEffect
  * Def
    * Modifiers: List\<CombatAttributeModifier\>
    * DurationType: Instant, Duration, Infinite
    * EffectTags: TagSet
    * EffectRequiredTags: TagSet
    * EffectBlockingTags: TagSet
    * EffectGrantedTags: TagSet
    * SourceRequiredTags: TagSet
    * SourceBlockingTags: TagSet
    * TransientRequiredTags: TagSet
    * TransientBlockingTags: TagSet
    * ClearEffectsWithTags: TagSet
  * Spec
    * Context: CombatEffectContext
    * Duration: float
    * EffectTags: TagSet
    * EffectRequiredTags: TagSet
    * EffectBlockingTags: TagSet
    * EffectGrantedTags: TagSet
    * SourceRequiredTags: TagSet
    * SourceBlockingTags: TagSet
    * TransientRequiredTags: TagSet
    * TransientBlockingTags: TagSet
    * ClearEffectsWithTags: TagSet
---------------------------------------------
* CombatAbilityTargetType
  * Single target
  * Multi Target
  * Area of Effect
  * Chain
* CombatAbilityCastType
  * Location
  * Target
  * Direction
  * None
* CombatAbilityTaskDelegate
  * parameters: List<Object>
  * 
  *
* CombatAbilityTask
  * Def
    * EventList: Map\<string, CombatAbilityTaskDelegate\>
  * Spec
    * TimeElapsed: float
    * TaskState: Idle, Running, Completed
  * Variations
    * WaitForTime
    * Hitbox Trace
    * Move Character
    * Spawn Projectile
    * Apply Effect
    * Teleport Player
* CombatAbility
  * Def
    * Slot: 0,1,2,3
    * AbilityTags: TagSet
    * GrantedTags: TagSet
    * CancelAbilitiesWithTags: TagSet
    * BlockAbilitiesWithTags: TagSet
    * CastRequiredTags: TagSet
    * CastBlockingTags: TagSet
    * SourceRequiredTags: TagSet
    * SourceBlockingTags: TagSet
    * TargetRequiredTags: TagSet
    * TargetBlockingTags: TagSet
    * Cooldown: float
    * CostEffect: CombatEffect
    * Payload: List\<CombatEffect\>
    * ExecutionGraph: Graph\<CombatAbilityTask\>
  * Spec
    * Cooldown: float
    * CostMagnitude: float
    * handle: int
    * CooldownRemaining: float
    * isAvailable: bool
    * isOnCooldown: bool
* CombatAbilityKit
  * BasicAttack: CombatAbilitySpec
  * CoreAbilities: List\<CombatAbilitySpec\>
  * Blessing: CombatAbilitySpec
---------------------------------------------
* CombatAgent
  * Def
    * AttributeDef: AttributeSetDef
    * AbilitySet: List\<CombatAbilitySpec\>
  * Spec
