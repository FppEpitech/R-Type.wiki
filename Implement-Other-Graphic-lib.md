### Guide for Developing a Graphic Library with `IGraphic` Interface

The `IGraphic` interface provides a structured API for creating and managing a graphic library, allowing you to render game visuals, manage shaders, handle user inputs, and configure camera settings. This guide explains each method in the `IGraphic` interface, helping developers implement a custom graphics library compatible with this interface.

---

### 1. **Basic Setup and Requirements**

To implement a graphics library, ensure the following:
- Use the `IGraphic` interface as a base class.
- Implement each pure virtual function specified in `IGraphic`.
- Follow platform-specific requirements for symbol exports (`EXPORT_SYMBOL` macro).
  
### 2. **Core Functions**

These functions form the core of the graphical library:

- **Initialization**: 
  ```cpp
  virtual void init(const std::string &windowName) = 0;
  ```
  Initialize the graphics module and set up the main window with `windowName`.

- **Window State**: 
  ```cpp
  virtual bool windowIsOpen() = 0;
  ```
  Check if the window is currently open.

- **Clearing and Displaying**:
  ```cpp
  virtual void clear() = 0;
  virtual void startDraw() = 0;
  virtual void endDraw() = 0;
  ```
  Use `clear` to reset the window, `startDraw` to initiate the drawing process, and `endDraw` to display everything drawn.

- **Window and Resolution Management**:
  ```cpp
  virtual std::pair<int, int> getWindowSize() = 0;
  virtual void setResolution(int width, int height) = 0;
  virtual void setFullscreen() = 0;
  virtual void changeResolution(int width, int height) = 0;
  virtual void changeFullscreen() = 0;
  ```
  - `getWindowSize`: Return the window's width and height.
  - `setResolution` and `changeResolution`: Set or modify the resolution.
  - `setFullscreen` and `changeFullscreen`: Control fullscreen mode.

---

### 3. **Rendering Objects**

To render models, textures, and text on the screen, implement the following:

- **Drawing 3D Models (OBJ)**:
  ```cpp
  virtual void drawOBJ(std::string objPath, float posx, float posy, float posz, float scale) = 0;
  ```
  Draw an OBJ model at `(posx, posy, posz)` with a specified `scale`.

- **Drawing Textures**:
  ```cpp
  virtual void drawTexture(std::string texturePath, float posx, float posy, float scale) = 0;
  virtual void drawTextureRect(std::string texturePath, float posx, float posy, float left, float top, float width, float height, float scale, unsigned char r, unsigned char g, unsigned char b, unsigned char a) = 0;
  ```
  - `drawTexture`: Draws a texture at the specified position and scale.
  - `drawTextureRect`: Draws a texture within a specified rectangular area.

- **Text Rendering**:
  ```cpp
  virtual void drawText(std::string text, float posx, float posy, int fontSize, std::string fontPath, unsigned char r, unsigned char g, unsigned char b, unsigned char a) = 0;
  ```
  Render text with specified font, color, and size at `(posx, posy)`.

- **HitBox Visualization**:
  ```cpp
  virtual void drawHitBoxes(std::vector<HitBox> hitBoxes, unsigned char r, unsigned char g, unsigned char b, unsigned char a) = 0;
  ```
  Draws hitboxes to visualize areas of collision.

---

### 4. **Shader Management**

These methods manage shaders:

- **Shader Initialization and Management**:
  ```cpp
  virtual void initShaderWithMap(std::unordered_map<std::string, std::string> shaders) = 0;
  virtual void initCurrentShader(std::string name) = 0;
  virtual void changeCurrentShader(std::string name) = 0;
  virtual void resetShader() = 0;
  ```
  - `initShaderWithMap`: Load shaders from a map where keys are shader names and values are paths.
  - `initCurrentShader`, `changeCurrentShader`, and `resetShader`: Control active shaders.

- **Shader Intensity**:
  ```cpp
  virtual void initShaderIntensity(float intensity) = 0;
  virtual float getCurrentShaderIntensity() = 0;
  virtual void changeShaderIntensity(float intensity) = 0;
  ```
  Control shader intensity with `initShaderIntensity` and adjust or retrieve the current shader intensity.

---

### 5. **Input Handling**

Implement input methods to check for keyboard and mouse events:

- **Keyboard**:
  ```cpp
  virtual std::size_t getKeyDownInput() = 0;
  virtual std::size_t getKeyPressedInput() = 0;
  ```
  - `getKeyDownInput`: Returns the key that is currently pressed down.
  - `getKeyPressedInput`: Returns the most recently pressed key.

- **Mouse**:
  ```cpp
  virtual std::pair<int, int> getMousePosition() = 0;
  virtual bool isMouseButtonPressed(MouseButtons button) = 0;
  virtual bool isMouseButtonDown(MouseButtons button) = 0;
  ```
  - `getMousePosition`: Gets the current mouse position.
  - `isMouseButtonPressed` and `isMouseButtonDown`: Check the mouse button states (left, right, middle).

---

### 6. **Audio Management**

Implement basic audio functions to play music and sound effects:

- **Play Music and Sounds**:
  ```cpp
  virtual void playMusic(std::string path) = 0;
  virtual void updateMusic() = 0;
  virtual void playSound(std::string path) = 0;
  ```
  - `playMusic` and `updateMusic`: Start and manage background music.
  - `playSound`: Play sound effects.

---

### 7. **Camera Configuration**

Configure and control the camera view with these methods:

- **Set Camera Position and Target**:
  ```cpp
  virtual void setCameraPosition(float posX, float posY, float posZ) = 0;
  virtual void setCameraTarget(float targetX, float targetY, float targetZ) = 0;
  virtual void setCameraSettings(float posX, float posY, float posZ, float targetX, float targetY, float targetZ, float upX, float upY, float upZ, float fovY) = 0;
  ```
  - `setCameraPosition`, `setCameraTarget`, and `setCameraSettings`: Set the position, target, and settings of the camera.

- **Field of View and Orientation**:
  ```cpp
  virtual void setCameraUp(float upX, float upY, float upZ) = 0;
  virtual void setCameraFovY(float fovY) = 0;
  ```
  - `setCameraUp`: Set the "up" direction.
  - `setCameraFovY`: Set the vertical field of view.

---

### 8. **Additional Window and Object Scaling**

These functions aid in scaling and resizing based on the window size:

- **Object Scaling**:
  ```cpp
  virtual std::pair<float, float> getSizeWithWindow(float width, float height) = 0;
  virtual float getScaleWithWindow(float scale) = 0;
  ```
  - `getSizeWithWindow`: Calculate new size based on window dimensions.
  - `getScaleWithWindow`: Adjust scale based on window size.

---

### 9. **Utility and Clean-up**

Use these additional functions to clean up and manage the graphics system:

- **Window Control**:
  ```cpp
  virtual bool closeWindow() = 0;
  ```
  - `closeWindow`: Closes the graphics window.

- **Model HitBox Retrieval**:
  ```cpp
  virtual std::vector<HitBox> getHitBoxesFromModel(std::string modelPath, float posX, float posY, float posZ, float scale) = 0;
  ```
  Retrieves `HitBox` data from a specified model, helping with collision detection.

---

### 10. **3D facilities**

To have a better 3D implementation, we give to you those structures:

```cpp
typedef struct Position3D {
    float x;
    float y;
    float z;
} Position3D;

typedef struct HitBox {
    Position3D min;
    Position3D max;

    bool hit(const HitBox& other) const {
        return (min.x <= other.max.x && max.x >= other.min.x) &&
               (min.y <= other.max.y && max.y >= other.min.y) &&
               (min.z <= other.max.z && max.z >= other.min.z);
    }
} HitBox;
```

---

### 11. **Compilation Requirements**

Each library implementing the IGraphic interface must be compiled as a shared library:

- On Linux: Compile to a `.so` file
- On Windows: Compile to a `.dll` file

### 12. **Usage**

When the compilation is done to run our engine with your graphic library, your executable need to be in `Game/Libs/Graphic`.*
And to be recognized by our program, it has to start by `libgraphic_` + **name** + `.so / .dll`.
(Here replace name by your library name).