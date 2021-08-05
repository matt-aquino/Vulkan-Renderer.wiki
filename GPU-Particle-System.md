### Description
Use Vulkan's Compute Pipeline to run calculations on a buffer of particles, and the Graphics Pipeline to render them to the screen
[Particles Updating](https://imgur.com/a/5kLGJST)

### Steps
1. Create a storage buffer and fill it with whatever particle data you want. I've elected to use the following:

```
struct Particle
{
   glm::vec3 position;
   glm::vec3 velocity;
   glm::vec3 color;
};
```

Since I want to use this as a vertex buffer, and read from it when recreating the swap chain, I set it up with TRANSFER_SRC_BIT, TRANSFER_DST_BIT, VERTEX_BUFFER_BIT, and STORAGE_BUFFER_BIT usages, along with the HOST_VISIBLE memory property. You can opt out of using TRANSFER_SRC and HOST_VISIBLE if you don't want to read back from it on the CPU and strictly keep it on the GPU.

2. Create a descriptor set and a descriptor set layout for the compute pipeline using VK_DESCRIPTOR_TYPE_STORAGE_BUFFER, and bind the storage buffer to the compute shader stage with VK_SHADER_STAGE_COMPUTE_BIT.

3. Create your pipelines. The compute pipeline is pretty much the same as setting up the graphics pipeline, in that we need to create a shader module to bind the compute shader, and bind your descriptor set layouts (and push constants if you wish to use them). In the graphics pipeline, we can set up vertex attributes for position and colors the same as any other vertex buffer. For the input assembly, we use point list topology.

4. Decide your synchronization. When we run the scene, we need to make sure that the compute shader waits for all vertex shader invocations to finish before writing to the storage buffer, and make sure that the vertex shader waits for the compute shader to finish writing to the buffer before using it. There are two ways to accomplish this: [pipeline barriers and subpass dependencies](https://github.com/KhronosGroup/Vulkan-Docs/wiki/Synchronization-Examples#compute-to-graphics-dependencies). I've opted to use subpass dependencies, although admittedly, I'm not sure if this is the most effective way to do this.

```
// vertex shader waits on compute shader
VkSubpassDependency computeFinishedDependency{};
computeFinishedDependency.srcSubpass = VK_SUBPASS_EXTERNAL;
computeFinishedDependency.dstSubpass = 0;
computeFinishedDependency.srcStageMask = VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT;
computeFinishedDependency.srcAccessMask = VK_ACCESS_SHADER_WRITE_BIT;
computeFinishedDependency.dstStageMask = VK_PIPELINE_STAGE_VERTEX_INPUT_BIT;
computeFinishedDependency.dstAccessMask = VK_ACCESS_MEMORY_READ_BIT;

// compute shader waits on vertex shader
VkSubpassDependency vertexFinishedDependency{};
vertexFinishedDependency.srcSubpass = 0;
vertexFinishedDependency.dstSubpass = VK_SUBPASS_EXTERNAL;
vertexFinishedDependency.srcStageMask = VK_PIPELINE_STAGE_VERTEX_SHADER_BIT;
vertexFinishedDependency.srcAccessMask = VK_ACCESS_SHADER_READ_BIT;
vertexFinishedDependency.dstStageMask = VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT;
vertexFinishedDependency.dstAccessMask = VK_ACCESS_MEMORY_WRITE_BIT;
``` 

5. Record command buffers. Decide on a work group size and dispatch your compute shader. Begin the render pass and make sure to bind the storage buffer with vkCmdBindVertexBuffers(...), then draw your particles. If you use pipeline barriers, you'll need to make sure that you use vkCmdPipelineBarrier(...) to wait for the vertex shader, then another vkCmdPipelineBarrier(...) to wait for the compute shader. 

If all went well, you should be seeing your particles render in whatever fashion you have set up in your shaders.

