## Game Architecture Options
`For each, define what they are, their pros and cons, and if they will be used in the project`
### Component
Components are essential to every Unity project because they define how objects in a game look, behave and interact. Without components, a game would just be an empty void. A component is a modular piece that is attached to a Game Object, and each Game Object can have multiple components. They are able to define the properties, behaviour and appearance. When a Game Object is selected, all attached components will appear as a list in the Inspector window. Unity provides many built-in components (e.g. Transform, Rigidbody, Collider, Camera) and developers can create their own custom C# scripts.

In the FPS project, components will be essential for creating every Game Object as they are necessary to create the appearance and functionality of gameplay.

### Inheritance
Inheritance is a fundamental concept in object-oriented programming (OOP). It allows a class (subclass) to derive variables and methods from another class (superclass) to add its own custom behaviour and extend additional functionality. In Unity, a example could be to create a base Movement script that can be inherited by the player and different enemy types. It avoids having to rewrite identicial or similar code and improves overall project readability and maintainability, especially in more large-scaled projects. 

The FPS project will certainly utilise inheritance, as it is simply good practice when coding. It ensures that behaviour can be easily extendible, reduces code duplication, and saves time on development by preventing the need to edit multiple scripts whenever anything is added or changed.

### Interface
An interface acts as a contract for how objects behave. It defines a set of abstract methods and properties that don't have any logic, that when implemented by a class, must be used. Interfaces are useful when different types of objects have similar interactions, but have different behaviours. For example, if we want objects in our game to take damage, we can create an IDamageable interface script (denoted by I at the beginning) to define a TakeDamage method. Any object that implements the IDamageable interface, whether its a crate, an explosive barrel, or an enemy, can be damaged.

As for using interfaces, they could be used in the project to make it easy for weapons to damage different object types without needing to separate code for each one.

## Architectural diagrams

`For each, include a diagram  (script names, variables, methods, relationships, etc.) and provide a brief description`

### Player Movement

The Player Movement interface has five classes including the PlayerInput class which control the players mechanics including movement,jumping and crouching. 
![Player Movement](https://github.com/kkrystellee/SGD213_2026-Assessment2-DoubleAAStudios-/blob/main/wiki_images/movement.png)

### Guns

The Guns interface...

### Grenade

The Grenadeinterface includes the main class of ThrowController which contains the Throw() method along with several fields that controls the grenade's behaviour such as damage and cooldowns.
![Grenade](https://github.com/kkrystellee/SGD213_2026-Assessment2-DoubleAAStudios-/blob/main/wiki_images/Grenade.png)

### AI Behaviour

The AI Behaviour interface...
