# Accessing the Mesh List Menus
The corresponding menu can be accessed by right clicking a model, polygon group, or polygon. Models have a mario icon, polygon groups have a complicated polygon icon, and polygons have a triangle icon. Models will be structured in the mesh list as follows:

Model0
* mesh0
  * polygon0
  * polygon1

Model1
  * mesh0
    * polygon0
    * polygon1

## Models
### Save as NUD  
Save the selected model as a NUD. Use this option when you are done making changes to a model. If you edit multiple models, you will have to save each model individually.   
### Make Metal  
Converts all the materials of the selected model to a metal material. This feature preserves normal and diffuse maps, meaning that the texture IDs of the diffuse map and normal map will be the same in the metal material. Materials that do not have a normal map will not use a metal material with a normal map.    
### Material
The [Material Inject XML](https://github.com/jam1garner/Smash-Forge/wiki/Material-Inject-XML) page contains more information on how to use this feature.
**Export as XML-** saves an XML file containing all the material data for the model. This file can be edited in any text editor.  
**Import from XML-** inject materials from an XML file. This is useful for transferring old materials to a new model.   
### Merge
Two models can be merged into one by right clicking one of the models and selecting `Merge > Below`
or `Merge > Above` to merge the model with the one below or above it, respectively.  

### Add Blank Mesh  

### Generate Tan/Bitan
Regenerate the tangents and bitangents for every polygon in the selected model using the normals and UVs. Resave the NUD
to save the new tangents and bitangents. Tangents and bitangents are generated automatically for
DAE imports.

## Polygon Groups  
### Reposition  
### Single Bind to Bone  
Opens a menu to select a bone from the VBN. The mesh will be rigged just to this
selected bone. This is useful for objects that don't deform and thus need only
a single bone.

## Polygons  
### Edit Material
Open a material editor for the selected polygon. See the NUD Material Editor page for more information. Many changes in the material editor will be rendered in real time in the viewport with Material Lighting enabled.    
### Copy Material
Opens a polygon selector to select what materials will be replaced with the currently selected material. Forge will crash if you try to copy a material to itself. Materials are linked until you close and reopen Forge, meaning that editing one instance of a copied material will affect all other instances.  
### Delete
Deletes the selected polygon. This cannot be undone.     
### Flip UVs (Vertical)    
### Flip UVs (Horizontal)   
### Smooth Normals
Average the normals of the selected polygon. This action cannot be undone.   
### Generate Tan/Bitan
Regenerate the tangents and bitangents for only the selected polygon using normals and UVs. Resave the NUD
to save the new tangents and bitangents. Tangents and bitangents are generated automatically for
DAE imports.
### Detach
The selected polygon will be detached from the current mesh and be added to a new
mesh.  
