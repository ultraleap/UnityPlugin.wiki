Shader variants are a Unity-specific feature that allows features to easily be turned on and off without writing a completely new shader.   They have some excellent [documentation on shader variants in the manual][] that goes into detail about what they are and why they are useful.  When using the graphic renderer, all of the default shaders use variants to allow different features to be enabled and disabled.  The included variants are:

 - `GRAPHIC_RENDERER_CYLINDRICAL` - Enabled when the shader will be displaying objects in a cylindrical space.
 - `GRAPHIC_RENDERER_SPHERICAL` - Enabled when the shader will be displaying objects in a spherical space.
 - `GRAPHIC_RENDERER_VERTEX_NORMALS` - Enabled when the mesh object has vertex normals.
 - `GRAPHIC_RENDERER_VERTEX_UV_0` - Enabled when the mesh object has texture coordinates in the 0 channel.
 - `GRAPHIC_RENDERER_VERTEX_UV_1` - Enabled when the mesh object has texture coordinates in the 1 channel.
 - `GRAPHIC_RENDERER_VERTEX_UV_2` - Enabled when the mesh object has texture coordinates in the 2 channel.
 - `GRAPHIC_RENDERER_VERTEX_UV_3` - Enabled when the mesh object has texture coordinates in the 3 channel.
 - `GRAPHIC_RENDERER_VERTEX_COLORS` - Enabled when the mesh object has vertex colors.
 - `GRAPHIC_RENDERER_MOVEMENT_TRANSLATION` - (Baked renderer only) Enabled when the baked renderer wants to support translation.
 - `GRAPHIC_RENDERER_TINTING` - Enabled when the shader will be displaying runtime tinting for the objects.
 - `GRAPHIC_RENDERER_BLEND_SHAPES` - Enabled when the shader will be displaying blend shapes for the objects.
 - `GRAPHIC_RENDERER_ENABLE_CUSTOM_CHANNELS` - Enabled whenever the shader is using any custom channels.

These variants are automatically enabled and disabled by the rendering methods, so you usually don't need to worry about them.  But there is a single situation where things are slightly different.

How Surface Shaders are Different
---------------------------------

[Surface shaders][] are treated slightly differently by the graphic renderer in a few ways.  They *always* have the following variants enabled (and if you create your own custom shaders you need to make sure you always include them!): 

 - `GRAPHIC_RENDERER_VERTEX_NORMALS` - Surface shaders always need normals
 - `GRAPHIC_RENDERER_VERTEX_UV_0` - Surface shaders always need a texture channel

For more information, you can check out the section on [writing your own shaders][].  The other important difference is that due to a Unity bug, and slow surface shader import, we have been forced to *disable* variants for surface shaders.  Importing a surface shader with all of the above variants can take up to 3 minutes even on a powerful computer, which would cause the import time for the Graphic Renderer Package to be terrible, due to it including a number of surface shader examples/defaults.

We have opted for a simple workaround.  Variants have been disable for all of the included surface shaders, but they can be enabled by the user if they want to use them!  This allows the large import time to be on the users terms, and is a lot more expected due to the controlled environment.  There are two ways to enable variants for a surface shader.  The first way is simple, just drag a surface shader into the shader slot of a rendering method, and you should see a warning dialog pop up that looks something like this:

![shader variant warning][]

When you press the button, it will first warn you of the long import times, and then *permanently enable variants* for that surface shader.  The long import time will only be experienced again if the shader needs to be imported again, which can happen when switching platforms, or when modifying the shader.  The other way to enable shader variants is to visit the [preferences menu][], where you will have more options for enabling and disabling variants.

Getting around the import issue
-------------------------------

The automatic shader variant enabling/disabling can be quite annoying even with the automatic enable/disable feature, especially if you are constantly in a situation where you need to re-import the shader.  The only way to get around the import time issue is unfortunately to remove the concept of variants all together by [writing your own shaders][].  You can write your shaders and manually enable or disable the variants you choose.  Just make sure that the features you have enabled on your graphic renderer match up!

[documentation on shader variants in the manual]: https://docs.unity3d.com/Manual/SL-MultipleProgramVariants.html
[Surface shaders]: https://docs.unity3d.com/Manual/SL-SurfaceShaders.html
[writing your own shaders]: https://github.com/leapmotion/UnityModules/wiki/Writing-Custom-Shaders
[shader variant warning]: http://blog.leapmotion.com/wp-content/uploads/2017/06/ShaderVariantWarning.jpg
[preferences menu]: https://github.com/leapmotion/UnityModules/wiki/Preferences-menu