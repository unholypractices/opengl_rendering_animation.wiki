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
Even more info [in the docs](https://docs.gl/gl4/glClear), but here is the example:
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
We should have a red window opened now!

Alright, pretty simple so far, let's kick it up a notch and finally get to render a triangle on our screen!

### Our first triangle, and what VAOs, VBOs and EBOs are

I will oversimplify this A ALOT, but what we are trying to do is basically send data to the GPU and tell it how to draw it...that's it really<br>
What are we sending? Well, mainly ```points``` that will be called from now on ```vertices``` that will have all sorts of details attached to them<br>
things like the position and color (for now).

Ok, now we sort of know what we will send to the GPU now let's see how we will go about putting the data together and actually sending it!<br>
For this we will use something called ```Vertex Array Object (VAO)``` which will be used in order to link multiple buffers together, these buffers, for us<br>
are ```Vertex Buffer Objects(VBOs)``` and a ```Element Buffer Object(EBO)``` which I will explain in a second.
Basically this is what we want!
![image](https://github.com/unholypractices/opengl_rendering_animation/assets/159090494/03e4f235-7dd5-4066-90bf-e853a3104006)

Ok, ok, I will try to explain what we will use these for and then show you the code.
We will basically put our vertices(our points) inside the ```VBO```<br>
And we will put the order in which the vertices should be connected, in the ```EBO```<br>

![image](https://github.com/unholypractices/opengl_rendering_animation/assets/159090494/1f398dc5-a55e-4f09-b213-b3949e914798)

Since we will be using triangle based models(meaning that the faces of the model will be arranged in triangles), we will group 3 points at a time!<br>
Alright, do you remember when I said we can have multiple things assigned to a vertex(one of the point we send)? In the above image we only sent a position, in the future we will send more stuff!<br>



