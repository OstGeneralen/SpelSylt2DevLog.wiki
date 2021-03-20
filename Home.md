# SpelSylt 2

SpelSylt 2 (or SS2) is a 2D game engine written in C++ as a hobby project between two programmers.

The first commit was made on May 2 2020 and it has been in fairly active development since then.

## Current Features
* Visual Scripting using Nodegraphs
* Code Generator
* Recompiling and reloading Game Code written in C++ without closing/reloading the engine
* Rendering
* Audio
* Physics
* Editor Suite
* Custom types optimised for use with the engine

## Third party libraries
* [GLEW](http://glew.sourceforge.net/) - OpenGL
* [GLAD](https://github.com/Dav1dde/glad) - OpenGL
* [Box2D](https://box2d.org/) - Physics
* [SFML](https://www.sfml-dev.org/download.php) (Being phased out from the engine currently)
* [DearImGui](https://github.com/ocornut/imgui) - Editor GUI
* [JSON For Modern C++](https://github.com/nlohmann/json) - JSON Reading/Writing

## Some examples
*Visual Scripting*
![Visual Scripting](https://i.imgur.com/O4BpazS.png)

*Custom markup + Code gen = Automatic editing and detection of custom types*
![editing custom types](https://i.imgur.com/vZwH9TG.png)

*Custom physics body shapes*
![body shapes (physics)](https://i.imgur.com/Jp7AJNK.png)