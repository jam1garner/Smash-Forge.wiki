# Minimum System Requirements
Smash Forge uses OpenGL for rendering models, LVD, bones, textures, etc.
Forge currently requires at least OpenGL and GLSL versions 3.30 for model and texture rendering.

# Reporting Rendering Issues
Rendering and shaders in Smash Forge are constantly be changed and improved. Due to the
nature of OpenGL, rendering may not work properly on certain systems.

## Shader Error Logs
Smash Forge can generate error logs for all of the shaders to better help the developers
debug shading issues. In addition, the logs contain basic system information to better
diagnose issues. Go to `File > Export Shader Error Logs` to save error logs for all shaders
to Forge's main directory. The following shaders will all generate error logs. If MBN files
don't render properly, you should check the MBN error log, for example. If nothing renders, this
most likely means your system is not current enough to support OpenGL and GLSL 3.30.

### Shader List
* MBN
* DAT
* NUD
* Texture (NUT Editor & Material Editor)
* Quad (currently not implemented)

### System information
```
Vendor: Intel
Renderer: Intel(R) HD Graphics 620
OpenGL Version: 4.5.0 - Build 22.20.16.4729  
GLSL Version: 4.50 - Build 22.20.16.4729
```
