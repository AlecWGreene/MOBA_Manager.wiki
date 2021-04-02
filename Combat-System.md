# Overview
The goal of this system will be to transfer the common gameplay model of the MOBA to a Data-Oriented design. It will seek to adapt the features of MOBAs like Smite and League of Legends to a framework similar to Epic Game's GameplayAbilitySystem. The detail to this system is important, because although the focus of this project is on the AI design, offering a complex and nuanced game for the agents to "solve" is critical.


To translate common Object Oriented Programming principles to Data Oriented Programming, we will use the Def-Spec-Handle paradigm.

**Def:** Represents the information necessary to create or instantiate an object.  
**Spec:** Represents a set of values to be used to instantiate a Def into a handle.  
**Handle:** Represents an instantiated Def. Usually indexed by an integer, handles will allow different subsystems to modify the same object by requesting the data container directly.  

Consider the following example

```CS
// Represent things that are persistent across instantiations
struct DogDef
{
    static string SpeciesFamily = "Canine";
    static int DogCount = 0;

    string breedName;
    Color furColor;
}

// Represents data specific to instances of the def
struct DogSpec
{
    DogDef def;

    string breedName;
    string name;
    int age;

    Color furColor;
    Color eyeColor;
}

// represents a dog instance, so that dogs with identical data can be differentiated besides comparing addresses
struct DogHandle
{
    int handle;
    DogSpec spec;
}
```