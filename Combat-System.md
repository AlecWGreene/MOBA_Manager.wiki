# Overview
The goal of this system will be to transfer the common gameplay model of the MOBA to a Data-Oriented design. It will seek to adapt the features of MOBAs like Smite and League of Legends to a framework similar to Epic Game's GameplayAbilitySystem. The detail to this system is important, because although the focus of this project is on the AI design, offering a complex and nuanced game for the agents to "solve" is critical.


To translate common Object Oriented Programming principles to Data Oriented Programming, we will use the Def-Spec-Handle paradigm.

**Def:** Defines the object's inherit properties. So similar to static properties, configuration properties, and global variables.

**Spec:** Represents specific instances of the Def. Instance variables, context references, etc.

**Handle:** Represents a reference to a Spec. Usually indexed by an integer, handles will allow different subsystems to modify the same Spec.