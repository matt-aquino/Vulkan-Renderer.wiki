### Description
Calculate the Mandelbrot set in a fragment shader and output to a fullscreen quad.

I followed Sascha Willem's guide on fullscreen quad rendering, which you can find [here.](https://www.saschawillems.de/blog/2016/08/13/vulkan-tutorial-on-rendering-a-fullscreen-quad-without-buffers/) 
He talks about the benefit of rendering a single triangle across the screen, instead of 2 triangles for the quad, but I think he forgets to mention something that I explain later (or maybe he just assumes we know it and can handle it ourselves ¯\\\_(ツ)\_/¯).

### Steps - C++
1. Create the scene as you normally would. When you get to the graphics pipeline, we're going to use an empty vertex state.

```
VkPipelineVertexInputStateCreateInfo vertexInputInfo = {};
vertexInputInfo.sType = VK_STRUCTURE_TYPE_PIPELINE_VERTEX_INPUT_STATE_CREATE_INFO;
vertexInputInfo.vertexBindingDescriptionCount = 0;
vertexInputInfo.pVertexBindingDescriptions = nullptr;
vertexInputInfo.vertexAttributeDescriptionCount = 0;
vertexInputInfo.pVertexAttributeDescriptions = nullptr;

VkPipelineInputAssemblyStateCreateInfo inputAssemblyInfo = {};
inputAssemblyInfo.sType = VK_STRUCTURE_TYPE_PIPELINE_INPUT_ASSEMBLY_STATE_CREATE_INFO;
inputAssemblyInfo.topology = VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST; // still keep the topology as a triangle list
inputAssemblyInfo.primitiveRestartEnable = VK_FALSE;
```

2. Decide on the maximum number of iterations and the divergence value. I use a mix of push constants and a UBO to handle updating and passing my variables to the fragment shader.

```
struct PushConstants 
{
	float width;  // screen width  (in pixels. I get this from the swap chain dimensions)
	float height; // screen height ^
} pushConstants;

struct UBO
{
	float xOffset;     // user inputs to move across and zoom into the image
	float yOffset;
	float zoom;        
	int numIterations; // our maximum number of iteration for our calculation
	float threshold;   // the divergence value for the function
} ubo;
```
Push Constants get stored in the command buffer, so rather than having to frequently update the command buffer when changing values, I just opted to only store the window dimensions in the push constants, and use a small UBO for the rest. Since the command buffers get remade **ONLY** when the window size changes (so the swap chain gets recreated), this is perfect for my purposes.

3. When you record your command buffers, your draw command is going to be `vkCmdDraw(commandBuffer, 3, 1, 0, 0);`
Even though we aren't __technically__ providing vertices to the vertex shader, we can still draw a triangle. We use `gl_VertexIndex` and some bit shifting to determine their UV coordinates.

### Steps - Shaders
1. In the vertex shader, we want to make sure we map the correct UV coordinates for the fragment shader.
```
void main()
{
	vec2 uv = vec2((gl_VertexIndex << 1) & 2, gl_VertexIndex & 2);
	gl_Position = vec4(uv * 2.0f - 1.0f, 0.0f, 1.0f); // remap from [0,1] to [-1,1]
}
```

2. In the fragment shader, you should make sure that you **flip the y-coord of the pixel you're looking at**. Since Vulkan renders top-down, instead of bottom-up, you'll be looking at the image upside down. But since it's a fractal, it all looks the same, flipped or not, so whether this is important to you is up to you. 
```
pixel = (2.0 * pixel - resolution) / resolution.y;
pixel.y *= -1.0; // flip the y coord
```
Other than that, that's about it! You can perform the calculation however you like, and use whatever coloring scheme works for you. Check the [fragment shader](https://github.com/matt-aquino/Vulkan-Renderer/blob/master/VulkanRenderer/shaders/Mandelbrot/mandelbrot.frag) to see what I do. I spent A LOT OF TIME messing around with different values and formulas to perfect the zoom, but a lot of the math still eludes me, so I left the functions I've come across in there for my own reference and knowledge. As a result, my shader isn't calculating the distance properly, and I'm simply scaling the pixel coordinate, which results in a very pixelated image the more I zoom. But I'm still very pleased with the result!


![mandelbrot_zoom](https://user-images.githubusercontent.com/78773594/163540620-b3a289b9-e636-4cbb-bc7c-339a650be040.gif)



