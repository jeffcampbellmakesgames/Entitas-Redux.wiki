# Overview

In this tutorial, we will walk through the basic workflow steps of EntitasRedux to include:
* A quick summary of what an ECS is.
* Getting an empty Unity project setup.
* Implementing one or more `Components`.
* Using code generation to populate our `Context` with the new `Components`.
* Creating a `System` and a Controller class.
* Create and destroy an `Entity`

## Essential ECS Concepts

EntitasRedux is an entity-component-system framework for Unity. In this architecture, a developer defines one or more `Components` representing distinct pieces of data about an `Entity` representing an object in the ECS simulation. A developer then implements `Systems` that represent the behavior or mechanical logic of the simulation working across multiple entities. In this way `Systems` are stateless executors of game logic while most of the game's data and state lies on the `Components` of `Entities` themselves; `Entites` are little more than a simple unique object whose state is entirely contained on its `Components` and does not contain any behavior of their own other than that imparted by `Systems`.

* **Components:** Data
* **Entities:** Simple Unique Objects
* **Systems:** Behavior/Mechanics/Logic

## Creating Components
TODO

## Code Generation
TODO

## Creating Systems
TODO

## Configuring Systems
TODO

## Creating and Destroying Entities
TODO
