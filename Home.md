# OpenGL Crash Course (Rendering + Animation)

Use this as your cheat sheet while learning.

**In this document we will have the following:**
<li>Setup our C++ environment</li>
<li>Rendering 3D models</li>
<i><ul>With bonus Toon Shading and Outlines (cartoon, anime style rendering)</ul></i>
<li>Implementing a very basic skeletal animation system</li>

## Setup our C++ environment
## Rendering 3D models
We will use the following libraries in order to get this working!
* GLFW (we use this mostly for creating our window)
* GLEW (we use this so we get full access to the OpenGL functions)
* GLM (we use this so we won't need to implement all the math from scratch, really neat library!)
* ASSIMP (we use this so we can import 3d models and animations, without the need to write our own parser!)

### Creating a window using ```GLFW```
Here is the [Window Guide](https://www.glfw.org/docs/3.3/window_guide.html) form the GLFW website, but here is the summary:
```cpp
#define GLFW_INCLUDE_NONE
#include <GLFW/glfw3.h>

int main() {
    glfwInit();
    int width = 1280;
    int height = 768;
    GLFWwindow* window = glfwCreateWindow(width, height, "Our Window Title", NULL, NULL);
    glfwMakeContextCurrent(window);
    glfwSwapInterval(1);

    while (!glfwWindowShouldClose(window)) {
        glfwSwapBuffers(window);
        glfwPollEvents();

        //
        // We can do things here
        //
    }

    glfwDestroyWindow(window);
    glfwTerminate();
}
```

Alright now that we have a window we can finally start using ```OpenGL```

### Initializing GLEW and our first OpenGL call
We simply have to call ```glewInit()``` and the OpenGL functions we want next!<br>
In our case, our first functions will be glClearColor()(so we select the color with which we will fill the window we clear) and glClear()<br>
```GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT``` these are simply flags that tell OpenGL we want to clear the colors and the depth buffers of our frame buffer(don't worry about it, we will maybe explain this later!)<br>
```cpp
#define GLEW_STATIC
#include "GL/glew.h"

#define GLFW_INCLUDE_NONE
#include <GLFW/glfw3.h>

int main() {
    glfwInit();
    int width = 1280;
    int height = 768;
    GLFWwindow* window = glfwCreateWindow(width, height, "Our Window Title", NULL, NULL);
    glfwMakeContextCurrent(window);
    glfwSwapInterval(1);
    
    glewInit();

    glClearColor(1, 0, 0, 1);
    while (!glfwWindowShouldClose(window)) {
        glfwSwapBuffers(window);
        glfwPollEvents();


        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    }

    glfwDestroyWindow(window);
    glfwTerminate();
}
```

Alright, pretty simple so far, let's kick it up a notch and finally get to render a triangle on our screen!

### Our first triangle, and what VAOs, VBOs and EBOs are





