# Material Presets  
If you do not have the material presets listed below, you should redownload the latest_commit.zip. Descriptions, images, and usage tips can be found in Part 2 of the material editing guide.  
* Character Mats
    * Mat01 [Beginners Material]
    * Mat02 [Standard Nrm Map]
    * Mat03 [Skin Ramp]
    * Mat04 [Metal NUD]
    * Mat05 [Metal Ganon Armor]
    * Mat06 [Metal Reflectivity Map]
    * Mat07 [Cel-Shade]
    * Mat08 [Material Colored Hair]
    * Mat09 [Satin Material]
    * Mat10 [Smash64 Look]
    * Mat11 [JoeTE Glow]
    * Mat12 [Bayo Hair Spec Ramp]
* Stage Mats
    * Mat01 [Regular]
    * Mat02 [Glow]
    * Mat03 [Diffuse + Light map]
    * Mat04 [DiffuseSpec + Reflection]
    * Mat05 [Water + Norm]
    * Mat06 [Water + Cubemap]
    * Mat07 [Diffuse + Norm]
    * Mat08 [Diffuse + Cubemap]
    * Mat09 [Diffuse + Cubemap+Norm]
    * Mat10 [Diffuse + Diffuse]
    * Mat11 [Regular + Colors]
    * Mat12 [Magma + 3 UV]
    * Mat13 [Diffuse + Refl + finalColor]
    * Mat14 [Clouds + Norm]
    * Mat15 [Cubemap + Norm + Char Reflection]

### Load Preset  
Replace the current material with one of the material presets. There are different presets for character and stage materials.
### Save Preset  
Saves the current material as a .NMT file you can use when loading presets. Place your material presets in the materials folder of the Smash Forge main directory.  

### Material Preview Images
Some of the character material presets now have preview images. I highly recommend redownloading Forge if you do not have the presets listed above. Material presets will not
be changed when Forge updates. Any material preset with a .png file of the same name in the `Preview Images` folder will display the image in the material selector. If you add
a preset to the `Character Mats` or `Stage Mats` folder, you can add a preview image as well. If you add `myMaterial.nmt`, for example. You will need to create a `myMaterial.png`.  

# Material Selector
Most materials will only have a `Material_0`. For materials with multiple layers, such as eyes with final smash materials, you will also be able to select the `Material_1`.

# Material Flags Tab  
##  Flags
The material flags represented in hexadecimal. Editing the values in the text box will update the material flags.
Some flags values will be rendered in the viewport. Changing the 4th byte will change the textures used.
## Blending  
This section controls alpha blending and alpha testing.
### SrcFactor
The source factor used for alpha blending.  
### DstFactor  
The destination factor used for alpha blending.  
### AlphaTest
Enables/disables alpha testing.  
### AlphaFunc
The function used to test whether a fragment passes or fails the alpha test.  
### Ref Alpha  
The comparison value used to discard fragments when alpha testing. Values are 0 - 255 rather than 0.0 - 1.0.  
### Cull Mode
Enables/disables face culling. Back or front faces can be culled.  
### z-Buffer Offset  

## Effects
### Shadows
### Glow

# Textures Tab  
## Textures  
Renders the RGB channels on the left and the alpha channel on the right for the selected texture.  
### Textures List  
Displays the texture types used for the current material. Changing the texture flags will update this list.  
## Texture ID
Displays the ID of the currently selected texture. If you want to change the ID, use the NUT Editor instead. The Texture ID should match a texture in the model.nut or a dummy texture ID.

## Texture Properties
### WrapModeX
The wrap mode can be either repeat, mirror or clamp.
### WrapModeY  
The wrap mode can be either repeat, mirror or clamp.
### Map Mode
This should just be left at TexCoord.
### Min Filter
The texure filtering method used for minimizing. This can usually just be left at `Nearest` or `Nearest_Mipmap_Linear`.
### Mag Filter
The texure filtering method used for magnification. Using `Linear` will prevent textures from looking jagged when zooming in. For low resolution spritework, such as Pac Man's ghosts, set this to `Nearest` to avoid blurring the textures.   
### Mip Detail

## 4th Byte (experimental WIP)
This section contains checkboxes for all of the different texture types. The checkboxes are disabled for now until texture flags are better understood. Changing the 4th byte will change what checkboxes are enabled in this section.


## Effects
### Shadows  

# Properties Tab  
### Properties  
A list of all the material properties of the selected material. You can add properties from the drop down menu or remove properties.    

### Param
Each material property has four parameters that can be edited. Researched parameters will have labels. Values that are still being researched will have the default labels of param1, param2, etc.    

### Param Sliders
Forge has sliders for each of the four params for quicker editing. The maximum parameter value possible using the slider depends on the material property and parameter. You can
enter values in the text boxes greater than the maximum value or smaller than the minimum value possible with the sliders.

### Description
A description of what the function of the four values for the material value. Usually, this is an RGB color with an additional parameter. See the material editing guide for more detailed descriptions and screenshots.    

# Material Editing Tutorial
You can find [Part 1](https://gamebanana.com/tuts/12139) and [Part 2](https://gamebanana.com/tuts/12214) of the material editing guide on Gamebanana. Part 1 covers many of the material properties and includes example images and explanations. Part 2 explains flags, material presets, textures, and other effects.
