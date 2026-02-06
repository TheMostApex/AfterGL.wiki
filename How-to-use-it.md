At the bottom of the CMakeLists.txt, put

target_link_libraries(MyGame AfterGL glfw)

Here's an example program:

#include <AfterGL.h>
#include <iostream>

int main() {
    // Initialize the layer (Width, Height, Title)
    if (!AfterGL::Init(1280, 720, "My AfterGL Game")) {
        std::cerr << "Failed to initialize AfterGL Layer!" << std::endl;
        return -1;
    }

    // The Main Game Loop
    while (AfterGL::IsRunning()) {
        // 1. Clear the screen to the signature AfterGL Purple
        AfterGL::Clear(0.45f, 0.0f, 0.9f); 

        // 2. Add your game logic/rendering here
        // (AfterGL is currently in 'Foundation Phase')

        // 3. Swap buffers and poll events
        AfterGL::Render();
    }

    // Cleanup the layer
    AfterGL::Close();
    return 0;
}


How to compile:

cmake_minimum_required(VERSION 3.10)
project(MyEpicGame)

# Find the AfterGL library on the system
add_executable(MyEpicGame main.cpp)

# Link your game to the AfterGL Compatibility Layer
target_link_libraries(MyEpicGame AfterGL glfw)