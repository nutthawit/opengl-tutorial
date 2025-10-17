## What is OpenGL

OpenGL is mainly considered an API (an Application Programming Interface) that provides us with a large set of functions that we can use to manipulate graphics and images. However, **OpenGL by itself is not an API, but merely a specification**, developed and maintained by the Khronos Group.

The OpenGL specification specifies exactly what the result/output of each function should be and how it should perform. It is then up to the developers implementing this specification to come up with a solution of how this function should operate. 

The people developing the actual OpenGL libraries are usually the graphics card manufacturers. Each graphics card that you buy supports specific versions of OpenGL which are the versions of OpenGL developed specifically for that card (series). 

There is one open-source implementation of the OpenGL specification called **Mesa**. Inside Mesa are a set of graphics drivers for each GPU brand (e.g., RadeonSI for AMD, i965/Iris for Intel, Nouveau for Nvidia), which translate OpenGL instructions into commands understandable by the GPU.

## State machine

OpenGL is by itself a large state machine: a collection of variables that define how OpenGL should currently operate. The state of OpenGL is commonly referred to as the OpenGL context. When using OpenGL, we often change its state by setting some options, manipulating some buffers and then render using the current context.

Whenever we tell OpenGL that we now want to draw lines instead of triangles for example, we change the state of OpenGL by changing some context variable that sets how OpenGL should draw. As soon as we change the context by telling OpenGL it should draw lines, the next drawing commands will now draw lines instead of triangles.

When working in OpenGL we will come across several state-changing functions that change the context and several state-using functions that perform some operations based on the current state of OpenGL.

## Objects

The OpenGL libraries are written in C and allows for many derivations in other languages. An object in OpenGL is a collection of options that represents a subset of OpenGL's state.

## GLFW (Graphics Library Framework)

GLFW is a Cross-platform open-source library that is used to manage necessary operating system details such as Window system, Handling input event. For example:

1. Window Creation: If you want to create a window, GLFW will help you to communicate with the backend window system (Win32 on Windows or Wayland on Linux).
2. Context Creation: GLFW will help you to create OpenGL Context and bind it to the created window.
3. Handling Input event: GLFW will manage input events that come from: Keyboard, Mouse, Joystick etc.
4. Buffer Management: GLFW will manage Buffer Swapping (or Double Buffering). This is a crucial mechanism to prevent screen tearing.
5. Manages time by calculating FPS and limiting the speed of the game animation.

Install GLFW on Alpine Linux:

```sh
doas apk add glfw-wayland-dev@testing
```

## GLAD

GLAD is a tool used for **loading OpenGL functions**. It is a crucial component to solve a complex technical problem inherent in using new OpenGL version.

**The Problem GLAD Solves:**

When you write OpenGL code:
1. Older OpenGL Functions (1.1): Basic functions from OpenGL version 1.1 are typically included directly in the operating system's standard libraries (like opengl32.dll on Windows or libGL.so on Linux) and can be called immediately.
2. Newer OpenGL Functions (>1.1): Functions added in newer OpenGL versions (e.g., OpenGL 3.3, 4.6) or Extension functions are not contained directly in the main system libraries. Instead, they reside within the manufacturer's Graphics Driver (NVIDIA, AMD, Intel).

Therefore, your application cannot call these new functions directly until it locates and "loads the address" of each function from the driver at runtime.

**GLAD works as follows:**

1. Code Generator: GLAD is not a single library file you download. It is primarily a web service where you select the API (OpenGL, Vulkan), the version (e.g., 4.6), and the extensions you want to use.
2. Code Generation: GLAD generates C/C++ source code (a .c and .h file) for you to include in your project.
3. Function Address Loading: The generated GLAD code's main job is to call OS-specific functions (like wglGetProcAddress on Windows or glXGetProcAddress on Linux/X11) to find the memory address (Function Pointers) for every OpenGL function you specified.
4. Cross-Platform Compatibility: GLAD hides the complexity of function lookup mechanisms that vary across operating systems and window systems (GLX, WGL, EGL). This allows you to write standard OpenGL code that works seamlessly across different platforms.

**How GLAD Works with GLFW**

- GLFW: Handles the creation of the window and a ready-to-use OpenGL Context.
- GLAD: After GLFW creates the context, you must call a function like gladLoadGL() to instruct GLAD to load the addresses of all the OpenGL functions from the context that GLFW prepared.

Simply put, GLFW sets up the stage, and GLAD is the one who brings the necessary equipment and performers (the OpenGL functions) onto that stage so the show (rendering) can begin.

Install GLAD on Alpine Linux:

```sh

```

> [!NOTE]
> Install `mesa-utils` if you want to use the `glxinfo` command.



