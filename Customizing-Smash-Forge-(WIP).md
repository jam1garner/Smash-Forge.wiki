# Forge Config File
The config file is saved in the Forge directory. You can edit the values in any text editor. You can also change the settings within the program itself and click file>save config. This will make your current settings the default settings every time Smash Forge is run. Not all settings can be saved to the config. The features below can be customized using the config file.   

## Editing the XML file
The config file for Smash Forge uses the XML format. Values are enclosed between between opening and closing braces in the form `<param>value</param>`. Groups of parameters are organized in the same way. Some parameters are not added to the config file by default, but you can easily add them to the corresponding section.  

## Config Settings
### Default Texture
The default texture used for displaying TexID errors in forge can be edited with the line `<default_texture>(texture location)</default_texture>`. Replace (texture location) with the file path to a texture on your computer.
### Floor Grid
Rendering of the grid can be enabled/disabled with `<enabled>True</enabled>/`.  
`<style>Normal</style>`  
`<color>Gray</color>`  
`<size>30</size>`  
### Viewport Background
`<render_background>True</render_background>`  
`<back_gradient_top>#1A1A1A</back_gradient_top>`  
`<back_gradient_bottom>#4D4D4D</back_gradient_bottom>`  
### Render Settings
`<type>Texture</type>`  
`<render_vertex_color>True</render_vertex_color>`    
`<render_normals>True</render_normals>`   
`<camera_light>True</camera_light>`  
`<use_normal_map>True</use_normal_map>`  
### Lighting  
`<render_diffuse>True</render_diffuse>`
`<render_specular>True</render_specular>`  
`<render_fresnel>True</render_fresnel>`  
`<render_reflection>True</render_reflection>`  
### FOV  
### Zoom Speed  
### Render Depth  
