### Why using scene configuration files ?

Scene configuration allows the game many things:

- Making an unlimited amount of levels (Server side)
- Making an unlimited amount of menus (Client side)
- Changing the game configuration at run time (No need to compile the game again)
- Having a user-friendly system (By reading the documentation, a user should be able to modify or create its own game configuration)

### From what is a configuration composed of ?

#### Creating the file:

For both client and server, make sure to go in this folder: `Game/GameData/Scenes/`

Now that you're in the right folder, you can create your configuration file, create a file named as you want in this directory.

### What the files are composed of ?

Each configuration file is written the same way. Here's an example of a file:

```json
{
    "keyBinds": [
    ],
    "entities": [
    ],
    "systems": [
    ],
    "eventHandlers": [
    ],
    "networkUpdate": [
    ],
    "menus": {
        "keyBinds": [
        ]
    },
    "music": "",
    "sounds": [
    ]
}
```

Note that the `menus` field isn't taken in account by the server side.

In this file, you can see 8 parts:

### The key Binds:

This part is an array of objects. Each object is composed of:

- A **Key**: A string which represents a keyboard input. (You can see the correspondences [Key-map](https://github.com/FppEpitech/R-Type/blob/main/Engine/Shared/Enum/KeyMap.hpp))

- A **Path**: 
    - The type of system that an input should run (For example, pressing Z can run the "move" system)
    - The name of another configuration file.

To defines key binds, just list all the keys and all the systems in a list of json objects:
```json
{
    "keyBinds": [
        {
            "key": "KEY_W",
            "path" : "libsystem_moveUp.so"
        },
        {
            "key": "KEY_SPACE",
            "path": "libsystem_shoot.so"
        },
        ...
    ]
}
```

Obviously, you can create as many key binds as you want In the limit of physical key binds.

### The Entities:

An entity is an object that is represented by a list of components. To see more details about components, check [here](https://github.com/FppEpitech/R-Type/wiki/ECS-Component).

For example, a wall can be represented by these components:

- Position
- Colour
- Direction
- etc...

So, to define entities, just list initialization systems of the entities you want:

```json
{
    "entities": [
        "libsystem_initBackground.so",
        ...
    ]
} 
```

### The Systems

A system is a function that modifies components of entities. To see more details about systems, check [here](https://github.com/FppEpitech/R-Type/wiki/ECS-System).

All the systems will be run every game loop.

To defines systems, just list all the systems in the same list:
```json
{
    "systems": [
        "libsystem_moveEntities.so",
        "libsystem_shootDestroy.so",
        ...
    ]
}
```

### The Event Handlers

An event handler is a function that modifies components of entities and other app modules, like the network. To see more details about systems, check [here](https://github.com/FppEpitech/R-Type/wiki/ECS-Event-Handlers).

All the event handlers will be run if an event of the same type is in the queue of events.

To defines event handlers, just list all ones in the same list:
```json
{
    "systems": [
        "libeventHandler_UpdateCamera.so",
        "libeventHandler_InitHitBox.so",
        ...
    ]
}
```

### The Network updates

The network updates part contains a list of objects, where each object links a component to a system.

These systems are used when the server sends updates to the client. If the update concerns a component that is listed in this object, the client will trigger the linked system.

Here's an example of a scene with nothing except network updates:
```json
{
    "networkUpdate": [
        {
            "component": "Position2DComponent",
            "path": "libupdate_position_component.so"
        },
        ...
    ]
}

```


### The Menus

The menus part only contains key binds to swap to menus.

Since the server has no menus, the server can't read this part.

In the key binds of the menus part, you can only put keys that links to menus json files.

For example, if you want a scene with nothing except a key bind to swap to a menu, you can do this:

```json
{
    "menus": {
        "keyBinds": [
            {
                "key": "KEY_SPACE",
                "path": "nextMenu.json"
            },
            ...
        ]
    }
}

```

### The Music

This field is very simple, just fill a music, and it will be played if the right handlers are present too.

Here's an example
```json
{
    "music": "Assets/Musics/InGame.wav"
}
```

### The Sounds

A sound is basically a noise that last a short amount of time (Like the noise of a shoot).
Here, you can list all the sounds and when do they need to be played

Here's an example of how you can add sounds:
```json
{
    "sounds": [
        {
            "key": "MOUSE_LEFT_CLICK",
            "path": "Assets/Sounds/ui-pop.mp3"
        }
    ]
}
```

### There are different types of systems !

There are systems that are only runnable from user inputs, like the "move" system, which can only be triggered by Z for example. (Non-exhaustive) (Has to be put in key binds part)

There are systems that can be run at any time, like the "display", which can be call every second to display for example. (Has to be put in systems part)

There are systems that initialize entities, which are run only one time. (Has to be put in entities part)

There are also event handlers, that are systems that executes only when triggered by an event.


### How to write your own configuration ?

To write your own configuration file, you'll need to think about which key binds do you want to set up or not, and to which action will they be linked. Either switching scene or running a system.

You'll also need to think about which entities you'll need, from which systems are they going to be composed, and how many you'll need.

Then, what network updates do you need, and which menus do you want to link to which scenes.

Finally, don't forget to list all the systems of the scene.

Basically, to create a new scene, fill your json file with this:
```json
{
    "keyBinds": [
    ],
    "entities": [
    ],
    "systems": [
    ],
    "eventHandlers": [
    ],
    "networkUpdate": [
    ],
    "menus": {
        "keyBinds": [
        ]
    },
    "music": "",
    "sounds": [
    ]
}

```

This is the base of a scene, then, you can just add key binds, entities, systems, etc... as you wish for your scene.