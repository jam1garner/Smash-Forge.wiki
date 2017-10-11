# light_set_param.bin
Forge can edit and save the light_set_param.bin from a stage's render folder. Forge will also label most of the values for easier editing.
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
Many of the important values from the light_set_param.bin can be previewed in Forge's viewport. Reading the values from the param files directly is not implemented at this time, so you will have to enter the values manually into the [Render Settings](https://github.com/jam1garner/Smash-Forge/wiki/Render-Settings). 
