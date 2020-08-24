## Overview

**NOTE:** This feature is coming in release [**v1.3.0**](https://github.com/jeffcampbellmakesgames/Entitas-Redux/milestone/3) in the near future and is not present in any active release. It can be tested by pulling the latest from `develop` on this repository.

A `Blueprint` offer's a developer a way to design groups of components that they can apply to an entity at will. Blueprints can be configured as a typical `MonoBehaviour`-derived component or a `ScriptableObject`. 

<img src="https://github.com/jeffcampbellmakesgames/Entitas-Redux/blob/develop/Docs/Images/blueprint_so_example.png" alt="Blueprint Example" width="500"/>

## Functionality
Each blueprint can contain a single instance of a distinct component type that context is associated with. When applied to an entity, a blueprint copies over all of the data from its local components to the passed entity as new components that are either replace existing components if already present or added as entirely new components This allows composition of an entity's data to be potentially constructed from one or more blueprints if desired.

**Example Blueprint API Usage**
```csharp
using UnityEngine;

namespace ExampleContent.Blueprints
{
    internal sealed class SceneBlueprintExampleController : MonoBehaviour
    {
        [SerializeField]
        private VisualDebugBlueprint _blueprint;

        private void Awake()
        {
            // Get the relevant context for this type of blueprint, spin up ten entities and apply the blueprint to
            // them. This results in all of those entities having the same components from the blueprint.
            var context = Contexts.SharedInstance.VisualDebug;
            for (var i = 0; i < 10; i++)
            {
                var entity = context.CreateEntity();
                _blueprint.ApplyToEntity(entity);
            }
        }
    }
}
```

When creating a scriptable blueprint, a context-specific create menu item is available when right-clicking in the project folder at `Create => EntitasRedux => _ContextName_ => Blueprint`. A similar `[AddComponent]` menu path exists for adding a blueprint behaviour component to a `GameObject`.

<img src="https://github.com/jeffcampbellmakesgames/Entitas-Redux/blob/develop/Docs/Images/blueprint_create_so_menu.png" alt="Blueprint Scriptable Object Create Menu" width="500"/>

## Code Generation
Each defined-context has their own blueprint classes generated via code-generation. For example, a context named 'VisualDebug` will generate the following code for blueprint support.

* **VisualDebugBlueprintBehaviour**:  A blueprint behaviour is a `Monobehaviour`-derived component useful for creating a blueprint as part of a scene or prefab.
* **VisualDebugBlueprint**: A blueprint is a `ScriptableObject`-derived type useful for creating a blueprint as a scriptable asset in the project.
* **IVisualDebugBlueperint**: An interface containing the methods that both of the above types share.

## Constraints

Blueprints take advantage of the native Unity `[SerializeReference]` attribute to enable polymorphic serialization of components as a list of `IComponent` instances. What this means is that Unity ultimately is doing the work to serialize components on a blueprint and all of the usual rules around Unity serialization also apply here (the list of constraints below is not exhaustive, but illustrates some of the common gotchas around this topic). 

* Components must be decorated with `[Serializable]` in order to be used on a blueprint for both serialization as well as the inspector UI which filters out all non-serializable components.
* Components with non-serializable members such as native C# `Dictionary<T,TV>`, `HashSet<T>`, etc... are not supported for blueprints, even if marked as serializable and show up in the UI as additional custom serialization work is needed from the developer to make those types support serialization.

An additional constraint for components to be useable by blueprints is that they must have a default constructor; this enables the blueprint inspector to instantiate them on demand from a developer.
