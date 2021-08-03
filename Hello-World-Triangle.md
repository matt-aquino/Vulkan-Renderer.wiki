## Description
Create a basic scene with Vulkan, rendering a triangle. Pretty much follows the [Vulkan Tutorial](https://vulkan-tutorial.com/Overview), with my own class divisions to organize the code a bit.

[Colored Triangle](https://imgur.com/a/uCFLJoI)

## Steps 
### Vulkan Setup - see [Renderer class](https://github.com/matt-aquino/Vulkan-Renderer/blob/master/src/Renderer.cpp)
1. Initialize Vulkan and SDL. Create the window, Vulkan instance, and render surface. 
2. Set up the devices. Choose a physical device that best fits your application's needs and create the interface (logical device). Since I designed this for my computer, which only has one GPU, I just choose that one. But you can follow the Vulkan Tutorial in implementing a solution to finding a suitable GPU.
3. Create the swap chain and swap chain images.
4. Set up the scenes. The renderer holds a vector of [VulkanScenes](https://github.com/matt-aquino/Vulkan-Renderer/blob/master/src/VulkanScene.cpp), which I can add to/remove from if I wish to cycle through different scenes. 
5. Run the scenes you wish to see.

### Triangle Scene
1. Create the uniforms. This can be done in a number of ways: push constants, uniform buffer objects (UBOs), and shader storage buffer objects (SSBOs). Each has is pros and cons, so I use a mix of UBOs and push constants to learn how to use each. I create a descriptor set and descriptor set layout with VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER. Each image in the swap chain also needs access to this buffer, so we create a uniform buffer for each image.
2. Create the render pass and graphics pipeline. Define every aspect of the graphics pipeline: input assembly, vertex attributes, rasterization, color blending, etc. 
3. Create the framebuffers. These are the attachments that the fragment shader will output to every frame.
4. Create the command buffers. These are responsible for storing the commands from our application and sending them to the GPU.
5. Create a vertex buffer. This step is optional, and the values for which can be hardcoded if the object is small enough. Vertex buffers are a great way to store mesh data. 
6. Record the command buffers. Bind the render pass, framebuffers, vertex buffers, descriptor sets, and draw the triangle.

Once finished, make sure the scenes get cleaned up. 