### Description
Load in an OBJ model with its associated MTL file. Create a vertex and index buffer based on mesh data, and render it to the screen. I used the medium chest from _The Legend of Zelda: Twilight Princess_, which you can find [here](https://www.models-resource.com/gamecube/zeldatwilightprincess/model/24421/)

[Zelda Chest](https://imgur.com/a/z9UhsnD)

### Steps
1. Load in the model. Set up a vertex buffer and an index buffer to ensure we don't create duplicate vertices. Read in its material values from the MTL file, and load in the texture image using stb.
2. Create the render pass. Create the color and depth attachments. Depth testing is needed to ensure proper rendering order. If this wasn't enabled, we would have the inside of the chest rendering on top of the outside, which is bad.
3. Create uniforms. Either use push constants, or create a UBO.
4. Create the graphics pipeline as normal. Pass the vertex bindings and attributes. In the rasterizer, set cull mode to VK_CULL_MODE_BACK_BIT.
5. Create the framebuffers. Make sure we create an image and image view for the depth buffer, and pass it into the framebuffer along with the color attachment.
6. Record the command buffers. Make sure we add a clear color for the depth buffer, bind vertex and index buffers, and draw model using vkCmdDrawIndexed(...).

If all went well, you should see the model rendering. 

Again, once finished, make sure any allocations get freed.
