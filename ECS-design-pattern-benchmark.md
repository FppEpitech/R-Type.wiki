# ECS Design Pattern Benchmark

Here's a comparative benchmark between Object-Oriented Programming (OOP) and Entity-Component-System (ECS) design patterns in the context of video game development:

- **[OOP](https://fr.wikipedia.org/wiki/Programmation_orient%C3%A9e_objet)**
- **[ECS](https://en.wikipedia.org/wiki/Entity_component_system)**

| Category            | OOP (Object-Oriented Programming)                                                                                                                                      | ECS (Entity-Component-System)                                                                                                               |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **Core Concept**    | Encapsulation of data and behavior in objects with inheritance and polymorphism.                                                                                      | Separation of data (components), behavior (systems), and entities as identifiers.                                                          |
| **Entity Representation** | Entities are represented as objects (classes) with properties and methods.                                                                                      | Entities are lightweight IDs, associated with components that hold data.                                                                   |
| **Modularity**      | Can be rigid; adding new behaviors often requires changing base classes or creating new subclasses.                                                                  | Highly modular; adding or changing behaviors only requires updating systems or components.                                                 |
| **Memory Usage**    | Can be inefficient if many objects inherit unneeded properties or methods.                                                                                            | More memory-efficient, as data is stored in flat structures (arrays) and accessed only when necessary.                                     |
| **Performance**     | Performance can degrade with deep inheritance hierarchies and complex polymorphism.                                                                                   | High performance due to cache-friendly linear data structures, especially in data-intensive operations.                                    |
| **Use Case**        | Best for smaller games with simpler relationships between objects.                                                                                                   | Ideal for larger, more complex games with many entities and varied behaviors.                                                              |
| **Development Speed** | Faster for smaller projects with straightforward class-based designs.                                                                                               | Slower initial setup due to the need to define systems and components, but scales better for large projects.                               |
| **Example**         | Commonly used in older or smaller games, like early platformers or puzzle games.                                                                                      | Widely used in large-scale, modern games; for example, Unity and Unreal Engine utilize ECS for performance.                                |
| **Debugging**       | Debugging can be easier since the flow of logic is tied to object hierarchies.                                                                                        | Debugging can be harder due to separation of data and behavior; errors might occur in systems or component mismatches.                     |

### Summary

- **OOP** is better suited for simpler or smaller games where inheritance hierarchies and object behaviors are manageable.
- **ECS** is highly modular, scalable, and performs better for larger games with numerous entities and behaviors. Its performance advantages stem from better memory access patterns and the ability to easily add new behaviors without altering existing structures.

The decision between OOP and ECS depends largely on the size, complexity, and performance requirements of the game.

Since we want to create a real game and modded engine for our R-Type project, we will use the **ECS pattern** for its performance and ability to manage entities efficiently without a large number of handmade classes.
