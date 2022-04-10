### Description
Load in an OBJ model with its associated MTL file. Create a vertex and index buffer based on mesh data, and render it to the screen. I used the medium chest from _The Legend of Zelda: Twilight Princess_, which you can find [here](https://www.models-resource.com/gamecube/zeldatwilightprincess/model/24421/).

Final Image: [Zelda Chest](https://imgur.com/a/z9UhsnD)

### Steps
1. Load in the model. I changed the way things are set up from previous commits, so reference the bottom of [HelperStructs.h](https://github.com/matt-aquino/Vulkan-Renderer/blob/master/VulkanRenderer/src/Renderer/HelperStructs.h) to see the new structs added. But essentially Mesh holds vertex data and material ID; Material holds color and texture data, and Texture is a wrapper for Vulkan image data.

2. Create the render pass. Create the color and depth attachments. Depth testing is needed to ensure proper rendering order. If this wasn't enabled, we would have the inside of the chest rendering on top of the outside, which is bad.

3. Create uniforms. I use a UBO for the MVP matrices and camera position, since UBOs can be updated easily without changing the command buffers themselves. 

4. Create the graphics pipeline as normal. Pass the vertex bindings and attributes. In the rasterizer, set cull mode to VK_CULL_MODE_BACK_BIT. In the DepthStencilState, enable depth testing and depth writing, and set the compare op to VK_COMPARE_OP_LESS. If you wish, you can also enable stencil testing, but it's not needed. For the material, I use push constants since the values sent in are small.

5. Create the framebuffers. Make sure we create an image and image view for the depth buffer, and pass it into the framebuffer along with the color attachment.

6. Record the command buffers. Make sure we add a clear color for the depth buffer. For each mesh in the model, bind its vertex and index buffers, the descriptor sets for its textures and the UBO, and set the push constant values for the material. Draw using vkCmdDrawIndexed(...).

If all went well, you should see the model rendering. 

Again, once finished, make sure any allocations get freed.
