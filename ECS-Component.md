# ECS Component

### What's a Component?

In our game engine, a **component** is a data structure that holds specific attributes related to an entity. Components are pure data; they do not contain any logic or behavior.

#### Examples of Components:

- **PositionComponent**: Holds x, y coordinates (and possibly z for 3D).
- **VelocityComponent**: Contains speed and direction.
- **HealthComponent**: Keeps track of the entity's health points.
- **SpriteComponent**: Holds information related to rendering, like texture or sprite sheet data.

### How to Write a Component

In our game engine, we enable developers and the community to create their own components in C++. Here’s a tutorial to help you get started by creating a `VelocityComponent`.

#### Step 1: Create the Header File

First, create a new file named `VelocityComponent.hpp`. Include the `IComponent` header file located in the `Server/include/` folder:

```cpp
#include "Server/include/IComponent.hpp"
```

#### Step 2: Define Your Component Class

Create your component class and ensure it inherits from the IComponent class.

```cpp
#include "Server/include/IComponent.hpp"

class Velocity : public IComponent
{
    // Class content will go here
};
```

#### Step 3: Implement the `getType()` Method

Since `IComponent` has a pure virtual method `getType()`, you must implement it in your component. This method allows systems to cast your component by its type. Ensure your type is unique to avoid conflicts with other components.

```cpp
#include "Server/include/IComponent.hpp"

class Velocity : public IComponent
{
public:
    const std::string &getType() // Override the pure virtual method of IComponent
    {
        return _type;
    };

private:
    std::string _type = "Velocity";
};
```

#### Step 4: Create a Constructor with the Data You Need

In a `Velocity` component, you likely need `x` and `y` values for speed. Define these values in the constructor.

```cpp
#include "Server/include/IComponent.hpp"

class Velocity : public IComponent
{
public:
    float x = 0.0f;  // Velocity x
    float y = 0.0f;  // Velocity y

    Velocity(float x = 0.0f, float y = 0.0f) : x(x), y(y) {} // Constructor for Velocity component

    const std::string &getType()
    {
        return _type;
    };

private:
    std::string _type = "Velocity"; // Unique type name for this component
};
```

**Using the Component in the Game Engine**

Once your component is created, follow these steps to make it accessible to the game engine.

#### Step 5: Create a `.cpp` File with `loadComponentInstance`

Create a `.cpp` file (e.g., `VelocityComponent.cpp`) and add this code:

```cpp
#include "VelocityComponent.hpp"

extern "C" IComponent* loadComponentInstance() {
    return new Velocity();
}
```

Here the content:

- You included your `hpp` file previously created with your component.
- Then the `loadComponentInstance` is the main function of your Component. When the game Engine will open your component, it's going to call the `loadComponentInstance()` function to get your `Velocity`. So be careful, `loadComponentInstance` is very **IMPORTANT!**

Compile your component thanks to this command in your **terminal**:
```shell
g++ -fPIC -shared -o theNameOfYourComponent.so yourFile.cpp
```

You created a file name `theNameOfYourComponent.so`, to use it in the game Engine, you just have to put this file in the `Server/lib/components/` folder.
The Game Engine will automatically open your file when running.

