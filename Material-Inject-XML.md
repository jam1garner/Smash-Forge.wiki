# Material Inject XML
<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Material XML/Material Inject XML.png" align="top" height="682" width="1024" ></a>  
Smash Forge contains functionality to edit materials manually using an XML file, similar to the old Material_Inject scripts. This version has fewer bugs, meaning that NUDs won't be incompatible with Forge after injecting. Anything you can do with Forge's Material Editor can be done with the XML file, but it gives you more manual control. XML is a specially formatted text file, so any text editor will be fine. I recommend Notepad++ or Atom.

### Exporting Materials
To export the materials as an XML file, right click the Model 0 in the mesh list and select "Export material as XML."
Choose a name that makes sense and save the file. Now you can open this file in a text editor.

### Importing Materials
When you're done editing the XML file, save it and import from XML by right clicking Model 0.


### Common Errors with Material Inject XML
1. The poly count is incorrect. Make sure "x" contains the correct number of polygon
groups for the line <NUDMATERIAL polycount="x"> (first line of xml file)  
2. The syntax is incorrect. The basic structure is ``<section start> section attribute </section end>``.


### Material XML Structure
``` xml
<mesh name="Rosetta_FaceM_VIS_O_OBJ_O_NOSORT_FAR">
  <polygon id="2">
    <material flags="9a211067" srcFactor="3" dstFactor="1" AlphaFunc="0" AlphaTest="0" cullmode="405" zbuffoff="0">
      <texture hash="40220003" wrapmodeS="1" wrapmodeT="1" minfilter="3" magfilter="2" mipdetail="6" />
      <texture hash="40220004" wrapmodeS="1" wrapmodeT="1" minfilter="3" magfilter="2" mipdetail="6" />
      <texture hash="40220015" wrapmodeS="3" wrapmodeT="3" minfilter="3" magfilter="2" mipdetail="6" />
      <texture hash="10080000" wrapmodeS="1" wrapmodeT="1" minfilter="3" magfilter="2" mipdetail="2" />
      <param name="NU_colorSamplerUV">1 1 0 0 </param>
      <param name="NU_lightMapColorOffset">0 0 0 0 </param>
      <param name="NU_specularParams">70 0.6 0 </param>
      <param name="NU_fresnelParams">1.02 0 0 1 </param>
      <param name="NU_fresnelColor">0.963 0.568 0.568 0.6 </param>
      <param name="NU_specularColor">0.6923077 0.5726193 0.5171539 1 </param>
      <param name="NU_aoMinGain">0.605 0.3222533 0.170005 0 </param>
      <param name="NU_blinkColor">0 0 0 0 </param>
      <param name="NU_alphaBlendParams">0 0 0 0 </param>
      <param name="NU_materialHash">1.071382E-16 0 0 0 </param>
    </material>
  </polygon>
</mesh>
```

The model is organized into meshes. Each mesh has a name that will match the name that appears in Forge's mesh list.
Under each mesh, you will have 1 or more polygon groups enclosed by the <polygon></polygon> tags. This is where you will find the values to edit.
The texture hash (or texture ID), flags, and material params can all be edited.
You can also perform more advanced edits that Forge wouldn't allow, which are covered in Part II of this series.
