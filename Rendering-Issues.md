# Minimum System Requirements
Smash Forge uses OpenGL for rendering models, LVD, bones, textures, etc.
Forge currently requires at least OpenGL and GLSL versions 3.30 for model and texture rendering.
Rendering for hitboxes, hurtboxes, LVD, bones, etc uses older featuers of OpenGL and should work
fine on most systems. Texture and model rendering used more advanced techniques, so these are more
likely to have issues.

# Enabling Legacy Shading (Experimental)
There are separate shaders designed for OpenGL 2.1 and GLSL 1.20. The shaders are
identical to the normal shaders, but bone animations will not display. Most systems
will support at least OpenGL 2.1. To enable legacy shading, set
`<OpenGL_2.10>False</OpenGL_2.10>` to `<OpenGL_2.10>True</OpenGL_2.10>` in the config.

# Reporting Rendering Issues
Rendering and shaders in Smash Forge are constantly be changed and improved. Due to the
nature of OpenGL, rendering may not work properly on certain systems.  

**If models appear invisible (just bones render)**
or the textures in the NUT Editor and Material Editor appear white, this is most likely a shader
issue. You can report issues in the #Smash-Forge channel of the Smash 4 Modding discord or on
GitHub directly. Please upload the appropriate shader error log when reporting issues.

**Forge crashes when opening models**
If Forge crashes when opening models, your system most likely doesn't support the necessary version of OpenGL. **Be sure you have downloaded the latest drivers.** Uploading a shader error log will still be helpful in this case. Some shader compilation errors may also cause crashes. Try enabling legacy shading if your system supports OpenGL 2.1 but not 3.30.

If there are issues with bones or LVD rendering, for example, this is most likely a bug within the program. Please report these issues so they can be fixed. Descriptions of what specifically is broken is necessary to diagnose these issues.

## Shader Error Logs
Texture_ErrorLog.txt
```
Program ID: 13
MaxUniformBlockSize: 572657868
Vendor: ATI Technologies Inc.
Renderer: Radeon (TM) RX 480 Graphics
OpenGL Version: 4.5.13474 Compatibility Profile Context 22.19.162.4
GLSL Version: 4.50

Vertex Shader
Attribute Count: 1
gl_VertexID, Position: -1

Uniform Count: 0

Fragment Shader
Attribute Count: 1
gl_VertexID, Position: -1

Uniform Count: 6
alphaOverride, Position: 0
renderAlpha, Position: 1
renderB, Position: 2
renderG, Position: 3
renderR, Position: 4
image, Position: 5
```
Smash Forge can generate error logs for all of the shaders to better help the developers
debug shading issues. In addition, the logs contain basic system information to understand what types of systems are having issues. If MBN files don't render properly, you should check the MBN error log, for example. If nothing renders, this means the shaders were not compiled correctly.

Go to `File > Export Shader Error Logs` to save error logs for all shaders
to Forge's main directory.

### Shader List
The following shaders will all generate error logs.  

| Shader | Error Log | Description |
| ------------- | ------------- | -----|
|MBN| MBN_ErrorLog.txt | 3ds Models |
|NUD | NUD_ErrorLog.txt | model.nud and other NUD files|
|DAT | DAT_ErrorLog.txt| melee models |
|Textures | Texture_ErrorLog.txt | NUT Editor & Material Editor |
|Quad  | Quad_ErrorLog.txt | *not yet implemented* |

### System information
The shader error log contains basic system information to see what systems are having issues with
rendering in Forge. Shaders are developed on modern AMD and Intel graphics, so we can't guarantee
that everything will work perfectly on other systems. Any supported Intel, AMD, or NVIDIA graphics should work, however. Keep in mind the error logs will look slightly for different systems. The following examples are of modern GPUS. The version numbers for each of the examples is 4.50, but each is formatted slightly differently. Only version 3.30 is required, which was released around 2010.

```
Vendor: ATI Technologies Inc.
Renderer: Radeon (TM) RX 480 Graphics
OpenGL Version: 4.5.13474 Compatibility Profile Context 22.19.162.4
GLSL Version: 4.50
```
```
Vendor: NVIDIA Corporation
Renderer: GeForce GTX 970/PCIe/SSE2
OpenGL Version: 4.5.0 NVIDIA 385.69
GLSL Version: 4.50 NVIDIA
```
```
Vendor: Intel
Renderer: Intel(R) HD Graphics 620
OpenGL Version: 4.5.0 - Build 22.20.16.4729
GLSL Version: 4.50 - Build 22.20.16.4729
```

### Shader Compilation Error Examples
<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Rendering Errors/forge shader error 1.png" align="top" height="auto" width="auto" ></a>  
<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Rendering Errors/forge shader error 2.png" align="top" height="auto" width="auto" ></a>  
<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Rendering Errors/forge shader error 3.png" align="top" height="auto" width="auto" ></a>  
