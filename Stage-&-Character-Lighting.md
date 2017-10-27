# light_set_param.bin
Forge can edit and save the light_set_param.bin from a stage's render folder. Forge will also label most of the values for easier editing. You can read more about editing param files in [Editing Param Files](https://github.com/jam1garner/Smash-Forge/wiki/Editing-Param-Files).
## light_set Structure
Stage can have up to 16 different lights used for stage models. Each light has an associated fog color. Character lighting is found under the `Misc` group.  
### Misc
* Character Lighting
    * Diffuse color
    * Ambient color
    * Fresnel Ground/Sky Colors
    * Shadow Parameters

### Light Set
* Some character lights
* Stage lights 0 - 15  

### Fog Set
* Fog sets 0 - 15

# Previewing Stage Lighting in Forge
<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Stage Lighting/Colliseum Render.png" align="top" height="auto" width="auto" ></a>  
Many of the important values from the light_set_param.bin can be previewed in Forge's viewport. Reading the values from the param files directly is not implemented at this time, so you will have to enter the values manually into the [Render Settings](https://github.com/jam1garner/Smash-Forge/wiki/Render-Settings). The render settings used for character and stage lighting are described below.


## Character Lighting
### Diffuse    
Diffuse lighting uses a directional light source. The color and intensity of the light is calculated using HSV values from the light_set_param.bin. The light is a simple directional source, so a single vector (direction) is used.

The diffuse lighting is separated into a diffuse and ambient component. A half lambert creates soft diffuse shading, similar to techniques used in TF2. The brightness of the half lambert term is used to blend between the diffuse and ambient colors, similar to the blending used with hemisphere lighting.

`diffuseLighting = mix(ambientColor, diffuseColor, halfLambert)`
* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the light.  

### Ambient   
* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the light.

### Fresnel
Hemisphere lighting combined with fresnel creates a rim lighting effect with control over the ground and sky colors. Hemisphere lighting blends between the sky and ground color based on the world normal of the object. Multiplying the hemisphere lighting calculation by one minus the angle between the world normal and the view vector creates the “rim” effect. The sky and ground angles can be used to rotate the fresnel lighting.

#### Fresnel Sky   
The sky color for the fresnel hemisphere lighting.

* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the light.

#### Fresnel Ground  
The ground color for the fresnel hemisphere lighting.
* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the light.

### Specular    
Specular lighting controls the color and intensity of the Blinn-phong specular term.  
The exponent can be either isotropic (NU_specularParams) or anisotropic (NU_reflectionParams). Specular lighting uses a directional light source. The color and intensity of the light is calculated using HSV values from the light_set_param.bin. The light vector and color are used to perform the specular calculations in the shader. The angle can be changed to rotate the specular light.  
`pow(dot(N, halfAngle), exponent) `
* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the light.

### Reflection    
Reflections use the cubemaps in the refection_cubemap.nut in the stage’s render folder. Materials can use either the low resolution cubemap or the more detailed higher resolution cubemap.
* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the cubemap reflections.

## Stage Lighting
### Diffuse Lights
* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity of the light.  

### Stage Fog    
Distance based fog provides a sense of depth to stages. The object’s color is blended with the fog color based on the distance between the object and the camera. Farther objects have a more intense fog. NU_fogParams controls the minimum and maximum intensities and distances for the fog effect. The fog color and brightness is calculated from HSV values in the light_set_param.bin.

* **Hue -** values range from 0 - 360.  
* **Saturation -** saturation values range from 0 - 1.0.  
* **Intensity -** the intensity (brightness) of the fog.

## Converting Values
### Misc  
| light_set_param.bin | Forge Render Settings |
| ------------- | ------------- |
|Fresnel Sky Hue Color| Character Lighting > Fresnel Sky > Hue|
|Fresnel Sky Color Saturation | Character Lighting > Fresnel Sky > Saturation|
|Fresnel Sky Color Intensity | Character Lighting > Fresnel Sky > Intensity|
|Fresnel Ground Hue Color| Character Lighting > Fresnel Ground > Hue|
|Fresnel Ground Color Saturation | Character Lighting > Fresnel Ground > Saturation|
|Fresnel Ground Color Intensity | Character Lighting > Fresnel Ground > Intensity|
|Diffuse Hue Color | Character Lighting > Diffuse > Hue|
|Diffuse Saturation | Character Lighting > Diffuse > Saturation|
|Diffuse Intensity | Character Lighting > Diffuse > Intensity|
|Ambient Hue Color | Character Lighting > Ambient > Hue|
|Ambient Saturation | Character Lighting > Ambient > Saturation|
|Ambient Intensity | Character Lighting > Ambient > Intensity|

### Light Set
Smash Forge currently only renders one light set. Hue, saturation, intensity, and rotation values can be used exactly as they appear in light_set_param.bin.

| light_set_param.bin | Forge Render Settings |
| ------------- | ------------- |
|Stage light 0-1| Stage Lighting > Diffuse Light 1|
|Stage light 0-2| Stage Lighting > Diffuse Light 2|
|Stage light 0-3| Stage Lighting > Diffuse Light 3|
|Stage light 0-4| Stage Lighting > Diffuse Light 4|

### Fog Set
Smash Forge currently only renders one fog set. Hue, saturation, intensity, and rotation values can be used exactly as they appear in light_set_param.bin. It's recommended to use the values from `Stage Fog 0` for best results.

| light_set_param.bin | Forge Render Settings |
| ------------- | ------------- |
| Hue | Stage Lighting > Fog > Hue |
| Saturation | Stage Lighting > Fog > Saturation |
| Brightness | Stage Lighting > Fog > Intensity|
