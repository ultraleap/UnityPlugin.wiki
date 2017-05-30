A graphic feature is a concept that cannot be rendered by itself, but is a description of an effect or modification that can be applied to an existing graphic.  A simple example of a feature is the ability to apply a tint to an object at runtime.  The concept of features allows you to selectively describe what you want your graphics to be able to do, and then let the rendering method optimize for the set of features that you have chosen.

A Graphical Feature is broken down into two distinct parts, the Feature itself, and Feature Data.  The Feature object is added to a rendering group, where global settings can be configured.  Feature data is added directly to a graphic, and controls per-graphic settings.

Texture Feature
---------------
The texture feature allows you to add textures to your graphics.  A texture feature has the following settings:

 - `Property` - The name that identifies this texture feature.  This is also the name of the material property that represents this texture.  By default, the name is _MainTex, which matches the default texture property name in Unity materials.
 - `Channel` - The uv channel that the texture will be tied to.  Must be a channel from 0 to 3.  This defines the connection between the texture and the uv coordinates located on the mesh it is being applied to.

Textures can be automatically atlased by the rendering method, check out the section on Atlasing for more information.
 
Sprite Feature
--------------
**Note** There is currently a bug in the Unity editor api that causes sprite data to be incorrect read under certain conditions.  Make sure you enter/exit play mode a few times if sprite features are not showing up correctly.

The sprite feature is very similar to the texture feature, and allows you to add sprites to your graphics.  The sprite has the same settings as the texture feature:

- `Property` - The name that identifies this sprite feature.  This is also the name of the material property that represents this sprite.  By default, the name is _MainTex, which matches the default texture property name in Unity materials.
- `Channel` - The uv channel that the sprite texture will be tied to.  Must be a channel from 0 to 3.  This defines the connection between the texture and the uv coordinates located on the mesh it is being applied to.

The Sprite feature has a number of specific advantages over the Texture feature:
 - It is able to provide extra sprite-specific data.  This can enable features like nine slicing, or non-rectangular image generation.
 - Sprites do not need to be packed by the special tool, letting you use the existing sprite packing workflow that you are familiar with.

The Sprite feature has the limitation that *all* sprites must exist on the *same* atlas in order to be used by a renderer.

Runtime Tint
------------
The Runtime Tint feature allows you to dynamically change the color of an object at runtime.  Even if you are using a mesh graphic with vertex colors enabled, you will not be able to change the color at runtime without using a runtime tint feature.  This feature does not have any specific renderer-wide settings, it simply allows you to specify a tint for each graphic.  This has the following effects for the built-in shaders:

 - `Built in unlit shaders` - The object's color is multiplied by the tint color.
 - `Built in surface shaders` - The object's Albedo is multiplied by the tint color.

Blend Shape
-----------
The Blend Shape feature allows you to blend between two different shapes when using a mesh graphic.  This feature can be very useful when you want to provide small animations to your graphics, such as a stretch or squash.  It can also be useful if you want to have your graphics undergo very subtle translations/rotations/scales but you don't want to eat the cost of supporting full movement for every graphic.  Like the runtime tint, there are no global settings, everything you want to configure is per-graphic:

 - `Amount` - The amount to blend from the default shape to the alternate shape.  Should be a value that ranges from 0 (default shape) to 1 (alternate shape).
 - `Type` - The type of shape to use for the alternate shape.  Allows you to choose between a few useful types:
   - `Translation` - Auto-generate the alternate shape based on a translation of the default shape.
   - `Rotation` - Auto-generate the alternate shape based on a rotation of the default shape.
   - `Scale` - Auto-generate the alternate shape based on a translation of the default shape.
   - `Transform` - Auto-generate the alternate shape by applying a full transformation to the default shape.
   - `Mesh` - Use a blend shape delta specified in the default shape.  (Usually created by a modeling program like Blender/Maya) 
 - `Translation` - If the type is set to Translation, this property specifies the amount to translate.
 - `Rotation` - If the type is set to Rotation, this property specifies the amount to rotate.
 - `Scale` - If the type is set to Scale, this property specifies the amount to scale.
 - `Transform` - If the type is set to Transform, this property specifies the position/rotation/scale to transform to.

Custom Channels
---------------
A Custom Channel is an advanced feature, and is only useful when you are writing your own custom shaders.  It allows you to upload custom per-graphic data into the GPU that you can access and use for your own effects.  The custom channel comes in 4 flavors, each defined by the data type they allow you to upload into the GPU:

 - `CustomFloatChannel` - Upload one float per graphic to the gpu.
 - `CustomVectorChannel` - Upload one float4 per graphic to the gpu.
 - `CustomColorChannel` - Upload one float4 per graphic to the gpu, but provide a nice color inspector on the graphic.
 - `CustomMatrixChannel` - Upload one float4x4 per graphic to the gpu.

Each channel must specify it's property name, which must match the material property used in the shader.  Custom properties are defined and accessed in a special way.  Instead of writing:

	uniform float _MyChannel;
    
You would write:

	DEFINE_FLOAT_CHANNEL(_MyChannel);
    
You must access the custom channel in the vertex shader.  Instead of writing something like:

	vertOut.value = _MyChannel;
    
You would instead write:

	vertOut.value = getChannel(_MyChannel);
    
Accessing And Using Feature Data Objects
------------------------------
When you want to access or use a feature data object, you have a few API's you can choose from.  You can always simply use the LeapGraphic.featureData list to iterate through all feature data objects attached to a given graphic, but there are also several utility methods provided for ease of use:

 - `GetFeatureData<T>` - Gets the *first* feature data object of type T and returns it.  If there is no feature data object of type T the method will return null.
 - `Get/SetRuntimeTint` - Gets or sets the runtime tint.  Internally this just calls GetFeatureData.
 - `Get/SetBlendShapeAmount` - Gets or sets the blend shape amount.  Internally this just calls GetFeatureData.
 - `GetCustomChannel` - Gets a custom channel object by name.  Internally just loops through the featureData list.
 - `SetCustomChannel` - Sets a custom channel value by name.  Internally this just calls GetCustomChannel.

It is **highly** recomended that if performance is a concern that you always use GetFeatureData or GetCustomChannel inside of an initialization callback and store a reference to the returned feature data object.  The mentality is much like the usage of GetComponent in that it is always a good idea to cache your references.

The other gotcha is that Get/SetCustomChannel do not function if the graphic is not currently attached to a group.  The reason for this is because the actual name of the channel is stored in the group, not the graphic!  So the name of a channel is actually not known until the graphic becomes attached.