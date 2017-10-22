Smash Forge contains functionality to edit materials manually using an XML file, similar to the old Material_Inject scripts.
This version has fewer bugs, meaning that NUDs won't be incompatible with Forge after injecting.
Anything you can do with Forge's Material Editor can be done with the XML file, but it gives you more manual control.


To export the materials as an XML file, right click the Model 0 in the mesh list and select "Export material as XML."
Choose a name that makes sense and save the file. Now you can open this file in a text editor.


XML is a specially formatted text file, so any text editor will be fine. I recommend Notepad++ or Atom.
The model is organized into meshes. Each mesh has a name that will match the name that appears in Forge's mesh list.
Under each mesh, you will have 1 or more polygon groups enclosed by the <polygon></polygon> tags. This is where you will find the values to edit.
The texture hash (or texture ID), flags, and material params can all be edited.
You can also perform more advanced edits that Forge wouldn't allow, which are covered in Part II of this series.
When you're done editing the XML file, save it and import from XML by right clicking Model 0.

Common errors with material inject XML:
The poly count is incorrect. Make sure "x" contains the correct number of polygon
groups for the line <NUDMATERIAL polycount="x"> (first line of xml file)  
The syntax is incorrect. The basic structure is   
``<section start> section attribute </section end>``.
``` xml
<param name="NU_colorSamplerUV">1 1 0 0 </param>```
