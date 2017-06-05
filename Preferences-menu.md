The Graphic Renderer module has some global preferences that can be configured by visiting the [preferences][] menu.  You will see a tab named `Leap Graphics` near the bottom, which should look something like this:

![leap graphics preferences][]

 - `Max Graphics Per-Group` - Describes the maximum number of graphics that can be attached to a group at once.  This limit is for shader purposes only, and is not a CPU constraint.  The number is set at 48 to start because different graphics apis support different number of graphics.  The maximum count also can depend on the features you are using, sometimes adding more features can remove the total number of graphics you can support.  Currently the best way to find out what the maximum count should be for your application is to just experiment with different values and see what works.  It's important to note that changing this value will cause a re-import of all shaders, so if you have any surface shaders with [variants enabled][] you might experience some long import times!
 - `Prompt when group changed` - Determines whether or not the system should warn the user when they are switching a graphic from one group to another with a different feature set.  When the target group has a different feature set, it can result in data being lost as the graphic is re-configured to have the correct set of feature data objects, which can be frustrating if that is not intended.
 - `Prompt for custom channel` - Determines whether or not the system should warn the user when they try to add a custom channel feature.  Custom channels require [writing your own shaders][] and so are not for the average user.  
 - `Enable/Disable all variants` - Allows the user to globally enable or disable all variants for graphic renderer surface shaders.  For more information on variants, visit the [shader variants][] section.

[preferences]: https://docs.unity3d.com/Manual/Preferences.html
[leap graphics preferences]: http://blog.leapmotion.com/wp-content/uploads/2017/06/GraphicRendererPreferences.jpg
[variants enabled]: https://github.com/leapmotion/UnityModules/wiki/Shader-Variants
[writing your own shaders]: https://github.com/leapmotion/UnityModules/wiki/Writing-Custom-Shaders
[shader variants]: https://github.com/leapmotion/UnityModules/wiki/Shader-Variants