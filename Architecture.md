## Game Architecture Options
### Component
Components are essential to every Unity project because they define how objects in a game look, behave and interact. Without components, a game would just be an empty void. A component is a modular piece that is attached to a Game Object, and each Game Object can have multiple components. They are able to define the properties, behaviour and appearance. When a Game Object is selected, all attached components will appear as a list in the Inspector window. Unity provides many built-in components (e.g. Transform, Rigidbody, Collider, Camera) and developers can create their own custom C# scripts.

In the FPS project, components will be essential for creating every Game Object as they are necessary to create the appearance and functionality of gameplay.

### Inheritance
Inheritance is a fundamental concept in object-oriented programming (OOP). It allows a class (subclass) to derive variables and methods from another class (superclass) to add its own custom behaviour and extend additional functionality. In Unity, a example could be to create a base Movement script that can be inherited by the player and different enemy types. It avoids having to rewrite identical or similar code and improves overall project readability and maintainability, especially in more large-scaled projects. 

The project will likely use inheritance to create simple base classes for shared behaviours such as for different throwable items.
### Interface
An interface acts as a contract for how objects behave. It defines a set of abstract methods and properties that don't have any logic, that when implemented by a class, must be used. Interfaces are useful when different types of objects have similar interactions, but have different behaviours. For example, if we want objects in our game to take damage, we can create an IDamageable interface script (denoted by I at the beginning) to define a TakeDamage method. Any object that implements the IDamageable interface, whether its a crate, an explosive barrel, or an enemy, can be damaged.

Interfaces could have relevance to the project where similar interactions is needed across a few game objects (e.g. an interface for taking damage).

## Architectural diagrams
The prototype will primarily follow a composition-over-inheritance design. Game objects such as the player and the enemy will use different attached scripts, which can be beneficial for decoupling. As this will be a simple prototype, inheritance and interfaces have limited use. However, they are mainly used for the weapons and damage system, which supports extendibility for additional features.


### Player Functionality
Includes scripts that will be attached to the player including different movement sets, a simple weapon system and a grenade. It also is planned to have usage in object pooling to reuse bullets for improved computational performance.

![player scripts](https://github.com/kkrystellee/SGD213_2026-Assessment2-DoubleAAStudios-/blob/main/wiki_images/Player_Scripts.png)

### AI Behaviour
A patrol and detect system for the enemy with a state controller, allowing for the addition of future behaviours such as a chase or shoot state.

<img src="https://github.com/kkrystellee/SGD213_2026-Assessment2-DoubleAAStudios-/blob/main/wiki_images/AI_Scripts" height="550">



