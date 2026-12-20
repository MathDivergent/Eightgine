# Eightgine

![Type](https://img.shields.io/badge/type-engine-%235a6770)
![Language](https://img.shields.io/badge/language-C%2B%2B-blue)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-red)
![Tests](https://img.shields.io/badge/tests-automated-yellow)
![Compilers](https://img.shields.io/badge/compilers-clang%20%7C%20gcc-orange)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://opensource.org/license/mit)

Eightgine is a modular C++20 game engine. This guide shows the project layout, the main design rules, and the planned role of each key class. Names marked **planned** describe the design; they are not ready-to-use APIs.

Latest stable version: [0.5.0](https://github.com/MathDivergent/Eightgine/releases).

## Project Layout

### Development Structure

```text
Project/
|-- CMakeLists.txt <------------------ Project build configuration
|-- CMakeEightgine.cmake <------------ Shared CMake helper functions
|-- Development/
|   |-- Engine/ <--------------------- Symlink to the selected Eightgine source
|   |   `-- ThirdParty/ <------------- External libraries
|   |-- Game/ <----------------------- Game source code and CMake files
|   `-- Configs/ <-------------------- Project configuration files
|-- PlugIns/ <------------------------ Plugin files used by the project
|-- Resources/ <---------------------- Game resources
`-- Intermediate/ <------------------- Generated/regenerated build files
```

<details>
<summary>Windows development layout</summary>

```text
...
|-- Intermediate/
|   |-- Windows/ <-------------------- Release build files
|   |-- Windows-Debug/
|   |-- Windows-RelWithDebInfo/
|   `-- Windows-MinSizeRel/
`-- Windows/ <------------------------ Executable and module libraries
    |-- <Project>.exe
    `-- *.dll
...
```
</details>

<details>
<summary>Linux development layout</summary>

```text
...
|-- Intermediate/
|   |-- Linux/ <---------------------- Release build files
|   |-- Linux-Debug/
|   |-- Linux-RelWithDebInfo/
|   `-- Linux-MinSizeRel/
`-- Linux/ <-------------------------- Executable and module libraries
    |-- <Project>
    `-- *.so
...
```
</details>

<details>
<summary>macOS development layout</summary>

```text
...
|-- Intermediate/
|   |-- macOS/ <---------------------- Release build files
|   |-- macOS-Debug/
|   |-- macOS-RelWithDebInfo/
|   `-- macOS-MinSizeRel/
|-- macOS/ <-------------------------- Executable
|   `-- <Project>
`-- Frameworks/ <--------------------- Module libraries
    `-- *.dylib
...
```
</details>

### Release Structure

```text
Project/
|-- PlugIns/ <------------------------ Shipped game plugins, if used
`-- Resources/ <---------------------- Shipped game resources
```

Do not include `Development` or `Intermediate` in a release package. Include only the platform folders used by the release.

<details>
<summary>Windows release layout</summary>

```text
...
`-- Windows/
    |-- <Project>.exe
    `-- *.dll
...
```
</details>

<details>
<summary>Linux release layout</summary>

```text
...
`-- Linux/
    |-- <Project>
    `-- *.so
...
```
</details>

<details>
<summary>macOS release layout</summary>

```text
...
|-- macOS/
|   `-- <Project>
`-- Frameworks/
    `-- *.dylib
...
```
</details>

## Architecture Rules and Principles

<details>
<summary>Space, World, Location, and resources</summary>

The target object tree is:

```text
Space -> World -> Location -> Game objects
```

- Space-level resources can be shared by all worlds.
- World-level resources can be shared by its locations.
- Location-level resources correspond to one location.

Activation a world or location should request its resources. Linked locations may be loaded early in the background.

*The engine may run several worlds and locations in one or more windows. This can support game levels, menus/editor/overlay views, and split screens.*
</details>

<details>
<summary>Module and tick order</summary>

The module lifecycle is:

1. Load module libraries and create module objects.
2. Start modules in dependency order.
3. Process active modules during each tick.
4. Stop modules in reverse start order.
5. Unload module libraries in reverse load order.

The work order in each tick is:

1. Read and send input events.
2. Run game logic and simulation.
3. Send the new state to audio.
4. Render the new state.

*The order is a rule for data flow. It does not require every task to run on one thread.*
</details>

<details>
<summary>Plugins, mods, and safety</summary>

Plugins must be distributed into the appropriate `PlugIns` folder, along with their dependencies. Release-version plugins must be validated and digitally signed with a private key controlled by the game's development team; however, this requirement does not apply to debug builds.
</details>

<details>
<summary>CMake helpers</summary>

Use the functions in `CMakeEightgine.cmake` **ONLY** to create and link engine/game targets. Plain CMake can still be used for variables, options, and control flow.

- `eightgine_add_module()` creates and configures a library target.
- `eightgine_add_executable()` creates and configures an executable target.
- `eightgine_add_dependency()` links a dependency target.
- `eightgine_configure_module_or_executable()` applies common configurations to an existing engine/game targets. It is mainly used by the other helpers.

</details>

<details>
<summary>Code style</summary>

There is no shared formatter file in the repository. Follow the style of nearby code.

- Use C++20 and four spaces for indentation.
- Put opening braces on a new line.
- Use include guards in headers.
- Use **PascalCase** for types, functions and variables.

  *For example `CModuleInterface`, `LoadModule`, `sSymbolName`.*

- Keep the existing type identifier prefixes where practical:
    - `A` for `Audio` and `Animation` module types;
    - `C` for `Core` module types;
    - `E` for `Editor` module types;
    - `I` for `Interactive` module types.
    - `L` for `Lighting` module types;
    - `N` for `Network` module types;
    - `O` for `Objects` module types;
    - `P` for `Platform`, `Physics` and `Particles` module types;
    - `R` for `Renderer` module types;
    - `S` for `Scripting` module types.

    *For example `CEngine`, `PFileSystemInterface`.*

- Keep the existing metaprogramming identifier suffixes where practical:
    - `C` for concepts;
    - `G` for `template template` parameters;
    - `H` for handler `typename`/`class` parameters and `using` type aliases;
    - `T` for `typename` / `class` parameters and `using` type aliases;
    - `V` for non-type parameters.

    *For example `ModuleFactoryH`, `ModuleT`.*

- Keep the existing variable name prefixes where practical:
    - `a` for stack-objects;
    - `b` for booleans;
    - `c` for containers;
    - `f` for floating-points;
    - `h` for handlers / function pointers;
    - `i` for signed integers;
    - `p` for pointers;
    - `s` for strings / path-objects;
    - `u` for unsigned integers.

    *For example `aInfo`, `cModuleNames`, `hModuleFactory`, `pModule`, `sModuleDir`.*

- Keep **East const** placement consistent where practical.

  *For example `bool const`, `std::string const&`, `CModuleInterface* const`.*

- Use `override` only when replacing a `virtual` method.
- Use **UPPER_CASE** names for macros and compile definitions.

    *For example `EIGHTGINE_MODULE_FACTORY`, `EIGHTGINE_WITH_EDITOR`.*

- Write comments only when they add useful information.
</details>

## Modules and Classes

<details>
<summary>Platform - Is an abstraction of platform-dependent code for the kernel. Contains native OS calls.</summary>

- PPlatform - Provides access to platform-independent code.
- PModuleControllerInterface - Designed to perform operations of loading and unloading modules.
- PFileSystemInterface - Designed to work with the file system.

</details>

<details>
<summary>Core - Includes basic elements of the engine that are used in other subsystems, as well as in the game itself.</summary>

- CMain - Describes the logic of the main engine loop.
- CTime - Allows you to get basic time information, adjust the frame rate, etc.
- CVector - A mathematical unit describing the displacement, scaling, rotation of an object in space.
- CObject - The minimum composite unit in space.
- CSpace - Is the game space, consists of worlds. All active worlds are processed.
- CWorld - Is a container for locations. Can be in plural quantity, and also in activated and deactivated state. Handles all active locations.
- CLocation - Is a basic unit for storing game objects, includes a viewport. Can be in plural quantity, and also in activated and deactivated state. Handles all active game objects.
- CViewport - Displays everything that the camera sees, that is, is responsible for where we see with the camera. Can be in plural quantity, that is, a viewport-camera pair.
- CCamera - Determines the position of the camera, projection and perspective, that is, is responsible for how we see with the camera.
- CWindow - Is a container of displayed viewports. Can be in plural quantity.
- CTransform - A mathematical unit combining the position, rotation, and scale of an object.
- SPosition - Mathematical unit responsible for the position of an object in space.
- SRotation - Mathematical unit responsible for the rotation of an object.
- SScale - Mathematical unit responsible for the scaling of an object.
- CPolygon - A closed chain of points describing the shape of an object.
- CMath - Consists of a set of mathematical functions, algorithms and operations that work with mathematical units.
- CResourceManager - Responsible for loading game resources, distributing them between worlds and locations.
- CEventManager - Handles all incoming events, such as input, in-engine and in-game events.
- CMemoryManager - Responsible for managing process memory.
- CReflection - Responsible for code reflection. Used for metainformation, serialization, editor, console.
- CSerialization - Responsible for serialization/deserialization of data. Used for storing data, for network packets, streaming.
- CObjectSchema - Is a serializable object. Used for marking an object, transmitting over the network.
- CWorkerThread - Provides the functionality of the execution thread.
- CThreadTask - A task for a pool thread. Can be in multiple quantities.
- CThreadPoolManager - Manages thread pools. Provides the ability to manage threads, task priority.
- CModuleManager - Responsible for registration, initialization, execution, cleaning, unloading modules.

</details>

<details>
<summary>Renderer - Contains classes for working with graphics.</summary>

- RTexture - A wrapper over a raw texture. Provides functionality for customizing textures.
- RSprite - Defines the visual component of an object in space.
- RSpriteComposite - Describes a stack of sprites for drawing. Used to control visibility.
- RRenderTarget - Describes the drawing canvas.
- RPostProcessManager - Provides functionality for working with a finished frame. Used for color correction, anti-aliasing, blurring.
- RRendererManager - Manages drawing windows and canvases.

</details>

<details>
<summary>Audio - Contains classes for working with audio.</summary>

- AAudio - Wrapper over raw audio. Provides functionality for setting up audio.
- ASound - Describes sound in space.
- AMusic - Describes music in space.
- AAudioManager - Manages activated audio.

</details>

<details>
<summary>Input - Contains classes for handling peripheral events.</summary>

- IMouseInput - Wrapper for handling mouse input events.
- IKeyboardInput - Wrapper for handling keyboard input events.
- IJoystickInput - Wrapper for handling joystick input events.
- IInputManager - Manages activated inputs.

</details>

<details>
<summary>Physics - Contains classes for programming physics.</summary>

- PMovementPhysics - Physics of moving objects.
- PDynamicPhysics - Physics of dynamic objects.
- PCollider - Describes a closed shape in space.
- PRayCast - Describes a ray (line) in space.

</details>

<details>
<summary>Scripting - Contains classes for programming state, behavior, scripts.</summary>

- SStateMachine - Describes a stack-based state machine.
- SExecutionTree - Describes the execution tree. Has similar functionality to the behavior tree.
- SScriptableObject - Provides functionality for scripting objects using Lua, ChaiScript, Python, and others.
- SScriptingContext - Describes the context of a scriptable object.

</details>

<details>
<summary>Objects - Contains classes for programming and developing game objects.</summary>

- OObjectComponent - Describes an object component.
- OStaticObject - Describes a static object in space.
- OKinematicObject - Describes a controlled object in space.
- ODynamicObject - Describes a dynamic object in space.

</details>

<details>
<summary>Lighting - Contains classes for programming and developing lighting.</summary>

- LStaticLight - Describes a static light source.
- LDynamicLight - Describes a dynamic light source.
- LShadow - Describes a shadow in space.
- LLightingEditor - Provides functionality for creating lighting.
- LShadowingEditor - Provides functionality for creating shadows.

</details>

<details>
<summary>Animations - Contains classes for programming and developing animations.</summary>

- AAnimationBase - Provides basic functionality for animation.
- ASpriteAnimation - Describes sprite animation.
- ASkeletalAnimation - Describes skeletal animation.
- AAnimationEditor - Provides functionality for creating animations.

</details>

<details>
<summary>Particles - Contains classes for programming and developing particles.</summary>

- PParticlesBase - Provides basic functionality for defining particles.
- PParticlesEditor - Provides functionality for creating particles.

</details>

<details>
<summary>Network - Contains classes for network programming.</summary>

- NConnectionBase - Provides basic functionality for network programming.
- NServer - Provides functionality for the server side.
- NClient - Provides functionality for the client side.
- NRemoteProcedureCall - Provides functionality for remote calling.
- NNetworkManager - Manages network communication.

</details>

<details>
<summary>Interactive</summary>

- IInteractiveBase - Describes a graphical interface object.
- IButton - Describes a clickable object.
- ISliderBlock - Describes a scrollable block.
- ISliderBar - Describes a scrollable slider.
- ICheckButton - Describes a check button.
- IRadioButton - Describes a radio button.
- ITextBox - Describes a text object.
- ITextField - Describes a text input object.
- IPanel - Describes a moveable interface object.
- IImage - Describes a rendered object.

</details>

<details>
<summary>Editor</summary>

- EDrawUtility - Provides functionality for rendering editor elements.
- EDetailsPanel - A panel that includes properties and components of objects.
- EObjectHierarchy - Describes the hierarchy of objects in space.
- EResourcesBrowser - Provides functionality for structuring and displaying resources.
- ELocationEditor - Provides functionality for editing locations.

</details>
