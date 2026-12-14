# Eightgine

![Type](https://img.shields.io/badge/type-engine-%235a6770)
![Language](https://img.shields.io/badge/language-C%2B%2B-blue)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-red)
![Tests](https://img.shields.io/badge/tests-automated-yellow)
![Compilers](https://img.shields.io/badge/compilers-clang%20%7C%20gcc-orange)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://opensource.org/license/mit)

Eightgine is a modular C++20 game engine. This guide shows the project layout, the main design rules, and the planned role of each key class. Names marked **planned** describe the design; they are not ready-to-use APIs.

Latest stable version: [0.3.0](https://github.com/MathDivergent/Eightgine/releases).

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

## Modules and Classes (TODO: retranslate from original)

Open a module to see its class roles. **Planned** means the class is part of the design, not part of the current API. Module entry classes exist in the source, but most have empty startup and shutdown methods.

<details>
<summary>Platform</summary>

- `PPlatform` stores the active platform implementations. **Current**
- `PModuleControllerInterface` loads libraries and finds their symbols. **Current**
- `PFileSystemInterface` provides paths to modules, plugins, and resources. **Current**

Default implementations are under `Platform/override/{Windows,Linux,macOS}`. A custom platform must implement the same interfaces.
</details>

<details>
<summary>Core</summary>

- `CMain` starts and stops the current runtime. A full game loop is **planned**.
- `CEngine` is the context passed to modules. It is empty today.
- `CModuleInterface` defines module startup and shutdown. **Current**
- `CModuleManager` stores module objects and names the module factory. Full lifecycle control is **planned**.
- `CTime` provides time and tick settings. **Planned**
- `CVector` provides common vector math. **Planned**
- `CObject` is the base part of a game object. **Planned**
- `CSpace` owns worlds and shared services. **Planned**
- `CWorld` groups locations. **Planned**
- `CLocation` holds game objects and a viewport. **Planned**
- `CViewport` defines the area shown by a camera. **Planned**
- `CCamera` defines the view and projection. **Planned**
- `CWindow` holds one or more viewports. **Planned**
- `CTransform` groups position, rotation, and scale. **Planned**
- `SPosition`, `SRotation`, and `SScale` store transform values. **Planned**
- `CPolygon` stores a closed shape made from points. **Planned**
- `CMath` holds math functions used by the engine. **Planned**
- `CResourceManager` loads and shares resources. **Planned**
- `CEventManager` sends input and game events. **Planned**
- `CMemoryManager` provides engine memory tools. **Planned**
- `CReflection` connects type data to tools and serialization. Reflection is now provided by `Eightrefl`; an engine layer is **planned**.
- `CSerialization` defines engine save and load work. Serialization is now provided by `Eightser`; an engine layer is **planned**.
- `CObjectSchema` describes data that can be saved or sent. **Planned**
- `CWorkerThread` runs work in the background. **Planned**
- `CThreadTask` is one unit of work for a worker pool. **Planned**
- `CThreadPoolManager` owns worker pools and schedules work. **Planned**
</details>

<details>
<summary>Renderer</summary>

- `RRendererModule` is the current module entry class.
- `RTexture` wraps a texture and its settings. **Planned**
- `RSprite` draws the visual part of an object. **Planned**
- `RSpriteComposite` groups sprites and controls their order. **Planned**
- `RRenderTarget` is a surface for drawing. **Planned**
- `RPostProcessManager` changes the finished image, for example its color. **Planned**
- `RRendererManager` manages drawing for windows and viewports. **Planned**
</details>

<details>
<summary>Audio</summary>

- `AAudioModule` is the current module entry class.
- `AAudio` stores loaded audio and playback settings. **Planned**
- `ASound` is one sound that can have a world position. **Planned**
- `AMusic` controls music playback. **Planned**
- `AAudioManager` manages active sounds and music. **Planned**
</details>

<details>
<summary>Input</summary>

- `IInputModule` is the current module entry class.
- `IMouseInput` reads mouse position, buttons, and events. **Planned**
- `IKeyboardInput` reads keys and key events. **Planned**
- `IJoystickInput` reads joystick or gamepad state. **Planned**
- `IInputManager` manages input devices and sends their events. **Planned**
</details>

<details>
<summary>Physics</summary>

- `PPhysicsModule` is the current module entry class.
- `PMovementPhysics` handles movement and collision checks. **Planned**
- `PDynamicPhysics` updates moving physical bodies. **Planned**
- `PCollider` describes an object's collision shape. **Planned**
- `PRayCast` checks a line through the scene. **Planned**
</details>

<details>
<summary>Scripting</summary>

- `SScriptingModule` is the current module entry class.
- `SStateMachine` manages a set of states. **Planned**
- `SExecutionTree` runs a tree of actions or decisions. **Planned**
- `SScriptableObject` gives an object script-based behavior. **Planned**
- `SScriptingContext` gives a script access to data and services. **Planned**
- Script language and runtime are still open choices.
</details>

<details>
<summary>Objects</summary>

- `OObjectsModule` is the current module entry class.
- `OObjectComponent` is a piece of data or behavior on an object. **Planned**
- `OStaticObject` is not moved by dynamic physics. **Planned**
- `OKinematicObject` is moved by game logic. **Planned**
- `ODynamicObject` is moved by physics. **Planned**
- `ObjectTemplate` describes how to create a configured object. **Planned**
- `ObjectModel` provides a setup that can be copied. **Planned**
</details>

<details>
<summary>Lighting</summary>

- `LLightingModule` is the current module entry class.
- `LStaticLight` describes a light with fixed settings. **Planned**
- `LDynamicLight` describes a light that can change during play. **Planned**
- `LShadow` describes shadow data. **Planned**
- `LLightingEditor` provides lighting tools. **Planned**
- `LShadowingEditor` provides shadow tools. **Planned**
</details>

<details>
<summary>Animations</summary>

- `AAnimationsModule` is the current module entry class.
- `ABaseAnimation` provides shared animation state and playback. **Planned**
- `ASpriteAnimation` plays sprite frames. **Planned**
- `ASkeletalAnimation` updates a skeleton. **Planned**
- `AAnimationEditor` provides animation tools. **Planned**

The base class was also called `AAnimationBase` in earlier notes. The final name is open.
</details>

<details>
<summary>Particles</summary>

- `PParticlesModule` is the current module entry class.
- `PParticlesBase` provides shared particle behavior. **Planned**
- `PParticlesEditor` provides particle tools. **Planned**
</details>

<details>
<summary>Networking</summary>

- `NNetworkModule` is the current module entry class.
- `NConnectionBase` stores shared connection state. **Planned**
- `NServer` receives client input and sends game updates. **Planned**
- `NClient` sends input and receives game updates. **Planned**
- `NRemoteProcedureCall` describes a call sent over the network. **Planned**
- `NNetworkManager` manages connections and messages. **Planned**

For network games, the planned model is server authority. Single-player games do not need to use networking.
</details>

<details>
<summary>Interactive UI</summary>

- `IInteractiveModule` is the current module entry class.
- `GBase` is the common UI object. **Planned; name is open**
- `GButton` is a clickable control. **Planned**
- `GSliderBlock` is the slider track or container. **Planned**
- `GSliderBar` is the movable slider handle. **Planned**
- `GCheckButton` is a toggle control. **Planned**
- `GRadioButton` is one choice in a group. **Planned**
- `GBox` and `GLayout` are possible container and layout types. **Open**
- `GTextBox` shows text. **Planned**
- `GTextField` accepts text input. **Planned**
- `GPanel` groups UI content. **Planned**
- `GImage` shows an image. **Planned**

UI should use object composition where possible. Candidate templates include buttons, sliders, panels, text boxes, text fields, and images. Events such as click, focus, move, scroll, and value change should match each control's behavior.
</details>

<details>
<summary>Editor</summary>

- `EEditorModule` is the current module entry class.
- `EDebugDrawUtility` draws debug shapes and lines. **Planned**
- `EDetailsPanel` shows the selected object's data and components. **Planned**
- `EObjectHierarchy` shows objects and their parent-child links. **Planned**
- `EResourcesBrowser` shows and sorts project resources. **Planned**
- `ELocationEditor` creates and edits locations. **Planned**

`EDrawUtility` is an earlier name for `EDebugDrawUtility`.
</details>
