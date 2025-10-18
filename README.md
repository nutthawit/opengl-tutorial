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

## Graphics pipeline

In OpenGL everything is in 3D space, but the screen or window is a 2D array of pixels so a large part of OpenGL's work is about transforming all 3D coordinates to 2D pixels that fit on your screen.
The process of transforming 3D coordinates to 2D pixels is managed by the **graphics pipeline**.
The graphics pipeline can be divided into two large parts: the first transforms your 3D coordinates into 2D coordinates and the second part transforms the 2D coordinates into actual colored pixels.

> [!NOTE]
> coordinates are numbers that describe a position in space. e.g. 2D coordinates used 2 axes (x, y), 3D coordinates used 3 axes (x, y and z) where x is left/right, y is up/down and z is forward/backward 

> [!WARNING]
> OpenGL doesn't simply transform all your 3D coordinates to 2D pixels on your screen; OpenGL only processes 3D coordinates when they're in a specific range between -1.0 and 1.0 on all 3 axes (x, y and z).

The graphic pipeline can be divided into several steps where each step requires the output of the previous step as its input. The GPU processing cores run small programs on the GPU for each step of the pipeline. These small programs are called **shaders**.

> [!NOTE]
> A **shader** is a small program that runs on the GPU to control -- how **coordinates** are transformed, how **pixels** are colored, how **lighting**, **textures**, and **shadows** appear.
> shaders are written in special language: **GLSL** (OpenGL Shading Language), **HLSL** (for DirectX), **WGSL** (for WebGPU).
>
> **Main types of shaders:**
>
> Vertex Shader: Transforms coordinates positions.
>
> Geometry Shader: Create or modify geometry
>
> Fragment (Pixel) Shader: Computes the final color of each pixel (using lighting, texture, alpha, etc.).

Below is an abstract representation of all the states of the graphics pipeline. *Note that the **blue sections** represent sections **where we can inject our own shaders.***

![graphic pipeline](https://learnopengl.com/img/getting-started/pipeline.png)

**As input** to the graphics pipeline **we pass in a list of three 3D coordinates** that should form a triangle in an array here called ***Vertex Data***; this vertex data is a **collection of vertices**. For simplicity's sake let's assume that each vertex consists of just a 3D position.

The first part is *vertex shader*. The main purpose is to transform 3D coordinates into different 3D coordinates.

The output of *vertex shader* is **optionally passed** to the *geometry shader*. It then generates a second triangle out of the given shape.

The *shape assembly* take input of *all the vertices* from the *vertex shader* (or *geometry shader*) and then assembles all the point(s); in this case two triangles.

The *rasterization* maps the resulting to the corresponding pixels on the final screen

> [!NOTE]
>  A **fragment** in OpenGL is all the data required for OpenGL to render a single pixel. 

The *fragment shader* calculates the final color of a pixel, and this is usually the state where all the advanced OpenGL effects occur.

After all the corresponding color values have been determined, the final object will then pass through one more stage that we call the *alpha test and blending stage*. 
This stage checks the corresponding depth value of the fragment and uses those to check if the resulting fragment is in front or behind other objects and should be discarded accordingly. 
The stage also checks for **alpha values** (alpha values define the opacity of an object) and **blends** the objects accordingly.

> [!NOTE]
> The **alpha value** represents a pixel's **transparency (or opacity)** -- how much you can see through it.
>
> **Numeric meaning**: 
>
> alpha 1.0 (255) is fully opaque mean the pixel completely covers what's behind it
>
> alpha 0.5 (128) is 50% transparent mean the pixel and background are blended
>
> alpha 0.0 (0) is fully transparent mean the pixel is invisible

> [!NOTE]
> **Blending** means **mixing color** of overlapping pixels -- usually a **foreground (source)** pixel and a **background (destination)** pixel -- based on their **alpha** values.

In mordern OpenGL we are **required** to defined at least a **vertex** and **fragment** shader 
**(there are no default vertex/fragment shaders on the GPU).**

## VBO (Vertex Buffer Objects)

VBO is data that lives on the GPU memory -- once uploaded.

```c
unsigned int VBO;
glGenBuffers(1, &VBO);
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```

What happens step-by-step:

1. `glGenBuffers` — asks OpenGL (the driver) to create a new buffer object handle (just an ID stored on the CPU side).

2. `glBindBuffer` — tells OpenGL that we’re going to work with this buffer.

3. `glBufferData` — sends your vertex data from CPU memory → GPU memory.

Once this happens, the actual vertex data resides in GPU VRAM (graphics memory).
The CPU keeps only a reference (the buffer ID) — it no longer directly owns or controls the data.

The reason behind using VBO is that we can send large batches of data (data is array of vertex, which will later refer to as **vertices**) all at once to the graphics card.
Without VBO, we would have to send data one vertex at a time.
Sending data to the graphics card from the CPU is slow.

`GL_ARRAY_BUFFER` is one of many types of OpenGL buffer objects. OpenGL allows us to bind to serveral buffers at once as long as they have a **different buffer type**.
We bind the newly created buffer to the `GL_ARRAY_BUFFER` target with the `glBindBuffer` function.

`glBufferData` is a function that copy data to the GPU memory.
Its first argument is the type of the buffer we want to **copy data into**.
The second is size of the data (in byte).
The third is the actual data we want to send.
The forth parameter specifies how we waht the graphic card to manage the given data.

- `GL_STREAM_DRAW`: the data is set only once and used by the GPU at most a few times.
- `GL_STATICDRAW`: the data is set only once and used many times.
- `GL_DYNAMIC_DRAW`: the data is changed a lot and used many times.

## VAO (Vertex Array Object)

VAO is a container that stores the state of vertex attribute configurations — basically, it remembers how your vertex data is laid out in GPU memory. It healps you organize and switch between different sets of vertex data.

**Think of it like this**:

    A **VAO** is like a "blueprint" that tells OpenGL:

        "When I draw, use this vertex kbuffer, with there attributes, at these offsets."





