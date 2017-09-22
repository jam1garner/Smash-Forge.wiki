# Material Presets  
**Load Preset-** replace the current material with one of the material presets. There are different presets for character and stage materials.  
**Save Preset-** saves the current material as a .NMT file you can use when loading presets. Place your material presets in the materials folder of the Smash Forge main directory.  
# Material Flags Tab  
##  Flags
The material flags represented in hexadecimal. Editing the values in the text box will update the material flags.
Some flags values will be rendered in the viewport. Changing the 4th byte will change the textures used.
## Blending  
**SrcFactor-** the source factor used for alpha blending.  
**DstFactor-** the destination factor used for alpha blending.  
**AlphaTest-** enables/disables alpha testing.  
**AlphaFunc-** the function used to test whether a fragment passes or fails the alpha test.  
**Ref Alpha-** the comparison value used to discard fragments when alpha testing. Values are 0 - 255 rather than 0.0 - 1.0.  
**Cull Mode-** enables/disables face culling. Back or front faces can be culled.  
**z-Buffer Offset-**  
# Textures Tab  
**Texture Preview-** renders the RGB channels on the left and the alpha channel on the right for the selected texture.  
**Textures List-** displays the texture types used for the current material. Changing the texture flags will update this list.  
**Texture ID-** displays the ID of the currently selected texture. If you want to change the ID, use the NUT Editor instead.  
## Effects 
**Shadows-**  
# Properties Tab  
**Properties-** a list of all the material properties of the selected material. You can add properties from the drop down menu or remove properties.     
**Param-** each material property has four parameters that can be edited. Researched parameters will have labels. Values that are still being researched will have the default labels of param1, param2, etc.     
**Description-** a description of what the function of the four values for the material value. Usually, this is an RGB color with an additional parameter. See the material editing guide for more detailed descriptions and screenshots.    

## Material Editing Tutorial
You can find [Part 1](https://gamebanana.com/tuts/12139) and [Part 2](https://gamebanana.com/tuts/12214) of the material editing guide on Gamebanana. This guide covers how to use Smash Forge to edit many of the material properties. Part 2 explains flags, textures, and other effects.