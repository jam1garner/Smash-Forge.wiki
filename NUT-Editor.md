## File  
### Open NUT
Open a NUT file from your computer.
### New NUT
Creates a new, empty NUT file.  
### Save NUT
Save the selected NUT file to the specified location.    
### Save NUT (ZLIB)
Save the selected NUT file with ZLIB compression to the specified location.
### Export Entire NUT
Save all textures from the selected NUT as DDS files to the specified folder. This does not preserve mipmaps for unmodified NUT files from the game.  
### Import Entire NUT
Imports all the DDS files from the specified folder and creates a new NUT.  

## Texture  
### Import
Import a DDS file from your computer into the NUT. PNG images can also be imported. Change the ID using the text box or the TexID feature.  
### Export
Export the selected texture as a DDS file to be used with other programs.  
### Remove
Deletes the selected texture from the NUT. This change will become permanent once you save the NUT.  
### Replace
Replace the selected texture with a DDS or PNG image on your computer.  
## Editing  
### Edit With Default Program
Opens the selected texture in the default program for .DDS files.    
### Pick Program to Edit With
Select a program to open and edit the selected texture.  
### Import Edited File
Import the edited version of the selected texture. This will replace the existing texture with the edited one. Select this option after saving and editing the texture.  
### TexID
Opens a window to select the type, character, and slot number for the new texture IDs. This affects all textures in the selected NUT. Values in the popup window are in decimal, but the texture list will display the values in hexadecimal.  

## Texture Settings Panel  
### Hash ID
The texture ID displayed in hexadecimal. Typing in the textbox will edit the texture ID of the selected texture. Save the NUT to save your changes.  
### RGBA
Enables/disables rendering of the Red, Green, Blue, and Alpha Channels for all textures in the NUT editor.   

## Editing Default NUTs in Forge
Due to differences in format, if you choose to use Smash Forge to edit a previously unedited NUT file from the game, you will need to recreate the NUT. This requires you to export the entire NUT and resave all the textures. Save the textures as DXT1 or DXT5 with mipmaps. Importing as PNG for ABGR textures will also work. Once you have resaved all the textures, you can import the entire NUT to create a new NUT. After completing these steps correctly, you can import, replace, and edit the textures as you normally would with a custom NUT file.

## Creating a New Custom NUT in Forge
Forge is a much easier method for creating custom NUT files than the previous method using NUT_Create. The easiest way to create a new NUT file is from a folder containing all the DDS files you want to import. The DDS files should have proper dimensions and format. Each value should be named based on the texture ID in hexadecimal. Textures should be named `40220001.DDS` rather than `MyTexture.DDS`, for example.  
