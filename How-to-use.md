Getting Started with AfterGL
AfterGL is a zero-configuration 2D engine. It handles batching, shaders, and GPU communication, allowing you to focus on game logic using pixel coordinates.

Project Structure
Organize your files as follows:

```
AfterGL/include/AfterGL.h

AfterGL/src/AfterGL.cpp

AfterGL/src/glad.c

main.cpp
```

Basic Code Template

```
C++

#include "AfterGL.h"

int main() {
    // Initialize the engine (Width, Height, Title)
    AfterGL::Init(1280, 720, "AfterGL Engine Test");

    while (AfterGL::IsRunning()) {
        // Clear the screen with a dark background
        AfterGL::Clear(0.1f, 0.05f, 0.2f);

        // Input handling
        if (AfterGL::IsKeyDown(AGL_KEY_W)) { /* Move Up */ }

        // Draw calls use pixel coordinates (X, Y, Width, Height, R, G, B)
        // (0,0) is the top-left corner
        AfterGL::DrawQuad(100, 100, 50, 50, 1.0f, 0.5f, 0.0f); 

        // Batch all draw calls and render to the screen
        AfterGL::Render();
    }

    AfterGL::Shutdown();
    return 0;
}
```

Compiling on Linux
The engine requires GLFW3, OpenGL, and the dynamic linker library. Use the following command:

Bash
```
g++ main.cpp AfterGL/src/AfterGL.cpp AfterGL/src/glad.c -o my_game \
    -I AfterGL/include \
    -lglfw -lGL -ldl -lpthread
```
Core Features
OpenGL 3.3 Core Profile: Uses a modern pipeline without legacy dependencies.

Batch Rendering: Minimizes draw calls by buffering data on the CPU and sending it to the GPU in a single pass.

Pixel Coordinates: Standardizes positioning so that window dimensions map directly to your input values.

Built-in Shaders: Shaders are compiled internally, removing the need for external GLSL files.