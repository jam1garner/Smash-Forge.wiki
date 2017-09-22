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
**Export as XML-** saves an XML file containing all the material data for the model. This file can be edited in any text editor.  
**Import from XML-** inject materials from an XML file. This is useful for transferring old materials to a new model.   
### Merge       
### Add Blank Mesh  
## Polygon Groups  
### Reposition  
### Single Bind to Bone  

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
### Detach-     
