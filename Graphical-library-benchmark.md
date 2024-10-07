For the R-Type project, we need to choose a graphical library to implement the client part.

We are considering these well-known technologies:

- **SFML** ([GitHub Repository](https://github.com/SFML/SFML))
- **SDL** ([GitHub Repository](https://github.com/libsdl-org/SDL))
- **Raylib** ([GitHub Repository](https://github.com/raysan5/raylib))
- **Irrlicht** ([Official Site](https://irrlicht.sourceforge.io/))
- **Ogre3D** ([GitHub Repository](https://github.com/OGRECave/ogre))

| Library   | Ease of Use                             | Performance                       | Graphics Support                   | Platform Support                      | Community and Documentation        | Feature Set                                 | Best Use Case                               |
|-----------|---------------------------------------- |-----------------------------------|------------------------------------|---------------------------------------|------------------------------------|----------------------------------------------|---------------------------------------------|
| **SFML**  | Easy to use, clean API                  | Good for 2D, limited 3D           | 2D focused, 3D via OpenGL          | Windows, macOS, Linux                | Large, well-documented            | Multimedia-focused, 2D rendering            | 2D games, multimedia applications           |
| **SDL**   | Intermediate, C-style API               | High performance, especially 2D   | 2D, extensible to 3D (OpenGL/Vulkan) | Windows, macOS, Linux, iOS, Android, consoles | Large community, well-documented | Full multimedia support (audio, input, threading, 2D/3D rendering) | 2D games, cross-platform apps, low-level control |
| **Raylib**| Beginner-friendly, simple API           | Good for both 2D/3D               | Basic 2D/3D                        | Windows, macOS, Linux, Android, HTML5, Raspberry Pi | Active, growing community        | Balanced 2D/3D, simple API                  | Prototyping, simple 2D/3D games             |
| **Irrlicht** | Moderate, slightly outdated          | Moderate for 3D, less optimized   | 3D-focused, some 2D support        | Windows, macOS, Linux                | Smaller, less active community     | 3D rendering, particle systems, shaders    | 3D games with moderate complexity           |
| **Ogre3D**| Advanced, complex API                   | High 3D performance               | Advanced 3D (PBR, shaders)         | Windows, macOS, Linux, some mobile   | Good docs, small community         | Full 3D engine with modern rendering       | Advanced 3D games and simulations           |

### Conclusion

**Raylib** is an excellent choice for our project, especially because we're looking for a **simple, beginner-friendly framework** that supports both **2D and 3D** game development for our R-Type. Its **easy-to-use API** is ideal for **prototyping** or **creating games**. With **cross-platform support**, it allows for broad deployment options without excessive setup.

While **Raylib** may not offer the **advanced 3D capabilities** of engines like Ogre3D or the low-level performance optimizations of SDL2, it provides a good balance of features that prioritize **ease of use** and **fast development** over deep customization or complex rendering. Our focus is on rapid game development with a minimal learning curve, and **Raylib** is a solid and practical choice.
