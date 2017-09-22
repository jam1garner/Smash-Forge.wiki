# Display Settings  
### Render Model  
### Render Bones  
### Render Camera Path  
### Render Floor
Enables/disables drawing the floor grid.  
### Render Background
Enables/disables drawing the background. The background color is black when disabled. Renders with alpha will have transparent backgrounds with this disabled.  


# Model Render Settings
### Show Vertex Colors
Enables/disables the rendering of vertex color and vertex alpha  
### Show Normals-    
### Material Lighting
Enables/disables material lighting. Material Lighting enables you to accurately preview NUD materials in real time in custom lighting conditions. This can reduce the need for in game testing of textures and materials.  
* **Diffuse-** half lambert shading with a diffuse/ambient color gradient.  
* **Fresnel-** hemisphere fresnel lighting with ground and sky colors. The exponent is controlled by NU_fresnelParams.  
* **Specular-** blinn-phong specular. The exponent is controlled by NU_specularParams for isotropic materials and NU_reflectionParams for anisotropic materials.  
* **Reflection-** cubemap and sphere map reflections.      
* **Values Rendered by Material Lighting-** NU_aoMinGain, NU_colorSamplerUV, NU_normalSamplerAUV, NU_effColorGain, NU_colorGain, NU_finalColorGain, NU_colorOffset, NU_diffuseColor, NU_specularColor, NU_specularColorGain, NU_specularParams, NU_fresnelColor, NU_fresnelParams, NU_reflectionColor, NU_reflectionParams, NU_softLightingParams, NU_customSoftLightParams, NU_alphaBlendParams  


### Use Normal Maps  
Enables/disables normal map rendering. Ambient occlusion, which is stored in the alpha channel of the normal maps will always be rendered, however.     
### Camera Light  
When enabled, all of the light rotation values for character lights will be overridden with 0. This does not affect stage lighting. Light will appear to shine from the camera.     
### Diffuse Intensity  
Intensity multiplier for the diffuse component. Diffuse lighting uses a color gradient between the diffuse and ambient color.        
### Specular Intensity  
Intensity multiplier for the specular component.    
### Fresnel Intensity  
Intensity multiplier for the specular component.      
### Ambient Intensity  
Intensity multiplier for the ambient portion of the diffuse component. Diffuse lighting uses a color gradient between the diffuse and ambient color.        
**Reflection Intensity-** intensity multiplier for the reflection component, which includes, cubemaps, stage cubemaps, and sphere maps.      
**Model Scale-**    

## Render Modes
### Texture  
Fully shaded with all textures and materials rendered. Allows for alpha blending.   
### Normals(Color)  
Displays the vertex normals remapped to a visible range. This mode is also affected by normal maps.     
### Normals(BnW)    
### Normal Maps  
 Displays the RGB channels of the normal maps. Alpha blending is disabled.  
### Vertex Color
Displays the RGB channels of the vertex color. Alpha blending is disabled.  
### Ambient Occlusion  
Displays the alpha channel of the normal maps, which is the ambient occlusion map. Alpha blending is disabled.  
### UVCoords  
The red channel is the U coordinate, the green channel is the V coordinates, and the blue channel is always 1. Alpha blending is disabled.  
### UVTestPattern  
Renders the model with a single UV test pattern texture for every model. This is useful for checking UV maps.  
### Tangents  
Displays the tangents remapped to a visible range. Black regions will cause issues with normal map rendering.  
### Bitangents  
Displays the bitangents remapped to a visible range. Black regions will cause issues with normal map rendering.  


### Character Lighting
**Diffuse**    
**Ambient**    
**Fresnel Sky**     
**Fresnel Ground**    
**Specular**    
**Reflection**      

### Stage Lighting
**Diffuse Lights**    

# System Information  
When reporting issues with model rendering, please include this information to help diagnose issues.  
### OpenGL Version:
The maximum shading language version supported by your computer. This should be at least 3.30 in order to use model rendering.  
### Renderer  
Displays the name of the renderer (GPU). Examples include Intel(R)HD Graphics 620, Radeon(TM) RX 480 Graphics, etc.
