Welcome to the GameEngine wiki!

## Tools/Resources to Create Project ##
1. **Language:** C++
2. **IDE:** Visual Studio 2015, 2017
3. **STL Library:** EASTL Library
    - <https://github.com/electronicarts/EASTL>
4. **Graphics API:** OpenGL with GLFW
5. **Graphics library:** GLFW
    - <https://github.com/glfw/glfw>

## Notes to consider when designing game engine ##
+ Use Doxygen comments for API documentation. Comment parameters, functions, classes, etc.

## Topics for optimization ##
+ Pragmas vs. include guards
    - This debate is pretty stupid for the most part. "#pragma once" should be used in header files.
+ Vulkan vs. OpenGL
    - Vulkan is a lower-level API than OpenGL; therefore we can use it for further optimizations. But since it will not be completely necessary for this project, OpenGL will be the preferred API. GLFW will allow us to transfer to Vulkan in the future if we want to.
+ Automated Object Factories
    - https://blog.noctua-software.com/object-factory-c++.html

## Helpful Links and Sources ##
- http://www.gamasutra.com/blogs/MichaelKissner/20151027/257369/Writing_a_Game_Engine_from_Scratch__Part_1_Messaging.php
- "The C++ Programming Language 4th Edition, by Bjarne Stroustrup"
- Atomic Game Engine: https://github.com/AtomicGameEngine/AtomicGameEngine