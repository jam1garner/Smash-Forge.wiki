# Minimum System Requirements
Smash Forge uses OpenGL for rendering models, LVD, bones, textures, etc.
Forge currently requires at least OpenGL and GLSL versions 3.30 for model and texture rendering.
Rendering for hitboxes, hurtboxes, LVD, bones, etc uses older features of OpenGL and should work
fine on most systems. Texture and model rendering used more advanced techniques, so these are more
likely to have issues.

# Reporting Rendering Issues
Rendering and shaders in Smash Forge are constantly be changed and improved. Due to the
nature of OpenGL, rendering may not work properly on certain systems.  

If models appear invisible (just bones render)
or the textures in the NUT Editor and Material Editor appear white, this is most likely a shader
issue. You can report issues in the #Smash-Forge channel of the Smash 4 Modding discord or on
GitHub directly. Please upload the shader error logs when reporting issues.

If Forge crashes when opening models, your system most likely doesn't support the necessary version of OpenGL. **Be sure you have downloaded the latest drivers.** Uploading a shader error log will still be helpful in this case. Some shader compilation errors may also cause crashes.

If there are issues with bones or LVD rendering, for example, this is most likely a bug within the program. Please report these issues so they can be fixed. Descriptions of what specifically is broken is necessary to diagnose these issues.

## Shader Error Logs
Smash Forge can generate error logs for all of the shaders to better help the developers debug
shading issues. In addition, the logs contain basic system information to understand what types of
systems are having issues. If MBN files don't render properly, you should check the MBN error log,
for example. *If the application crashes when opening all of a certain model or texture file (ex:
all NUDs), this is most likely means your system does not properly support OpenGL 3.30.*

Go to `File > Export Shader Error Logs` to save error logs for all shaders to the `Shader Error
Logs` folder in Forge's main directory. Please send a zip of all the error logs rather than sending
all the files individually.

### System information
The shader error log contains basic system information to see what systems are having issues with
rendering in Forge. Shaders are developed on modern AMD and Intel graphics, so we can't guarantee
that everything will work perfectly on other systems. Any supported Intel, AMD, or NVIDIA graphics should work, however. Keep in mind the error logs will look slightly for different systems. The following examples are of modern GPUS. The version numbers for each of the examples is 4.50, but each is formatted slightly differently. Only version 3.30 is required, which was released around 2010. *Older versions of OpenGL will not be supported at this time.*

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
This is usually caused by an issue with the vertex shader, which controls vertex positions and animations.

<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Rendering Errors/forge shader error 2.png" align="top" height="auto" width="auto" ></a>  
This is usually caused by an issue with the fragment shader, which controls the shading of the model.

<a href="url"><img src="https://github.com/jam1garner/Smash-Forge/wiki/Images/Rendering Errors/forge shader error 3.png" align="top" height="auto" width="auto" ></a>  
Textures or screen shaders will appear solid black or solid white for a shader error, depending on the graphics driver.
