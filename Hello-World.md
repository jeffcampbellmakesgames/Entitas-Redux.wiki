# Overview

In this tutorial, we will walk through the basic workflow steps of **EntitasRedux** to include:
* A quick summary of what an ECS is through essential concepts.
* Setting up Unity for **EntitasRedux** and **Genesis**.
* Implementing one or more `Components`.
* Using code generation to populate our `Context` with the new `Components`.
* Creating a `System` and a Controller class.
* Create and destroy an `Entity`

## Essential ECS Concepts

**EntitasRedux** is an entity-component-system framework for Unity. In this architecture using **EntitasRedux**, a developer's general workflow consists of:

* Defining one or more `Components` representing distinct pieces of data about an `Entity` representing an object in the ECS simulation. 
* Executing code-generation using **Genesis** in the Unity Editor to create and/or extend the **EntitasRedux** framework for those `Components`.
* Implementing `Systems` that represent the stateless behaviour or mechanical logic of the simulation working across multiple entities. 

In this way `Systems` are stateless executors of game logic while most of the game's data and state lies on the `Components` of `Entities` themselves; `Entites` are little more than a simple unique object whose state is entirely contained on its `Components` and does not contain any behaviour of their own other than that imparted by `Systems`.

**Overview**
* **Components:** Data
* **Entities:** Simple Unique Objects
* **Systems:** Behaviour/Mechanics/Logic

## Setting up a Unity project with EntitasRedux
There are a few quick, easy steps to getting a project setup:
* Follow the instructions [here](https://github.com/jeffcampbellmakesgames/Entitas-Redux#installing-entitas-redux) for adding the library to your project. I would recommend using OpenUPM to install this library and it's dependencies as it removes the need for manually importing any dependencies. At the conclusion no matter how you've chosen to import the library, you should have both **EntitasRedux** and it's dependency **Genesis** (the code-generation library) imported. 
* Create a `GenesisSettings` asset by right-clicking in the **Project** window and selecting `Create => JCMG => Genesis => GenesisSettings`. This asset contains the configuration information needed for the code-generation steps of **EntitasRedux** to generate the application-specific framework code based on component's you've defined.
* Select the newly created `GenesisSettings` asset. There are a few settings to update or identify here:
    * By default zero code generation plugins are imported; this can be rectified by selecting the **Auto Import** button underneath the **General Code Generation** section.
    * By default, any code-generated files are placed into `Assets/Generated`. This can be changed to a more desirable location by changing the relative path underneath the **Output Directory** section.
    * Finally, two `Context` are defined underneath the **EntitasRedux Context Names** section. In short, a `Context` is an equivalent concept to an ECS World in other frameworks, i.e, a separate simulation space each with its own distinct entities and potentially components. The two starting `Context` are "Game" and "Input"; for the purpose of this tutorial these can be left alone.

Once this has been completed, pressing `CTRL + Shift + G` on Windows or `CMD + Shift + G` on macOS will execute a code-generation run. This should produce a set of barebones **EntitasRedux** framework code for the defined context(s) with zero components.

## Creating Components
A component defines a piece of data associated with an entity. A component is implemented as a plain-old CSharp object (POCO) that 
 implement `IComponent`, has a default empty constructor, and exposes its data as public fields. This enables **EntitasRedux** during code generation to scaffold it such that code is generated for the `Context` and `Entity` it's associated with, enables internal pooling for component instances, etc...

As an example of a type of data a component might represent, we may want to be able to associate a 2D position with an entity. To create a component for this purpose, create a new file called `PositionComponent` and add the contents below.

```csharp
public class PositionComponent :  IComponent
{
    public int x;
    public int y;
}
```

This component will be associated with the default or first defined context in the `GenesisSettings` asset when code-generation takes place. If we wanted to associate this component with a specific `Context`, we could add it's attribute to the component as well. This would result in that component during code-generation being associated only with that `Context`. As a general rule, it is a best-practice for design to only associate components with a `Context` where they relate to the intent of the simulation space it represents and are expected to be used on its entities.

```csharp
[Game]
public class PositionComponent :  IComponent
{
    public int x;
    public int y;
}
```

Now after code-generation takes place this `PositionComponent` will only be associated with entities on the `GameContext`. Pressing `CTRL + Shift + G` on Windows or `CMD + Shift + G` on macOS to execute a code-generation run will propagate this component through the `GameContext`, creating additional entity APIs for adding, getting, replacing, and removing the `PositionComponent`.

## Creating Systems
A system represents a specific stateless mechanical behaviour of zero or more entities in a given `Context`. An implementation of a system is typically done by implementing one or more system interfaces depending on the frequency or type of logic desired. This enables a developer to decide the type of object a system should be, whether that be a plain-old CSharp object (POCO), `MonoBehaviour`, or `ScriptableObject`.

* `IInitializeSystem` => A system that executes setup logic prior to having other potential system methods executed.
* `ITearDownSystem` => A system that executes logic one when a system is in the process of shutting down.
* `IFixedUpdateSystem` => A system that executes one or more times based on the number of times the Unity update method `FixedUpdate`.
* `IUpdateSystem` => A system that executes once per render frame based on the Unity `Update` method.
* `ILateUpdateSystem` => A system that executes once per render frame based on the Unity `LateUpdate` method.
* `ICleanupSystem` => A system that executes once per render frame after all `ILateUpdateSystem` instances have executed.

TODO System Code Example

## Configuring Systems
TODO

## Creating and Destroying Entities
TODO
