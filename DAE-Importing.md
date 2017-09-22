## Importing a DAE to use with Smash Forge
NUD files can be created in Smash Forge from models in the DAE format. This allows for importing custom models. The most reliable method to get a DAE to work with Forge is to export the FBX from 3ds Max with the axis set to z-up under advanced options. Open the FBX file in Noesis and export as DAE. Open the DAE file in Smash Forge and select the appropriate import settings. Other methods of generating a DAE file may work, but it is recommended to use [Noesis](http://richwhitehouse.com/index.php?content=inc/_projects.php&showproject=91) before importing the model for the best results.

## Import Options

**Flip UVs -** Vertically flips the texture coordinates (UVs)  
**Rotate 90 -** Rotates the imported model 90 degrees along the X Axis  
**Remove \#\#\# from Mesh Name -** Removes the "\#\#\#" text that is generated in some 3D modelling programs  
**Import Textures -** Imports all textures associated with the model into the NUT Editor, as long as their names are 1 to 8-digit hexadecimal numbers and are either dds or png image files  
**Ignore Vertex Colors (sets all to 127) -** Sets all Vertex Colors on the model to 127, 127, 127  
**Divide Vert Color by 2 -** Divides the value of each color channel by 2 for all parts of the model with Vertex Colors  
**Smooth Normals -** averages the normals of the imported model.  
**Use Stage Material -** assigns a basic stage material to all models. The material flags will be set to A4011041.   
**Scale -** Scales the imported model using this value as a multiplier.  
**Open VBN-** models may have the incorrect orientation when importing. This can usually be fixed by opening the appropriate VBN file from the import menu before clicking "import."    
**Vert Type -** precision of the vertex normals, tangents, and bitangents. Use Normals, Tan, Bi-Tan, Half Float (Half Float) for best results. Using the float option currently causes issues with tangents and bitangents.    
**Bone Type -** precision of the skin weights. This is best set to Bone Weight(Float).