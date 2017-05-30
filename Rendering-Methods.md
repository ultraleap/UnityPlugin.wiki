A Rendering Method is a body of code that takes in a list of graphics, the features connected to those graphics, and performs some action to display those graphics to the user.  The specific implementation is completely up to the decision of the rendering method.  As such, the API for a rendering method is extremely simple:

 - A rendering method gets callbacks for OnEnable/OnUpdate/OnDisable during both runtime and edit time.
 - A rendering method can get access to the group it is attached to, which contains the list of graphics to display and the features that are attached.

With these two things, the rendering method must decide how to go about displaying the graphics to the screen.  For example, a very simple rendering method that wanted to display a mesh graphic might simply loop through each graphic and call Graphics.DrawMesh() using the mesh obtained from the graphic.  There are three rendering methods packaged with the graphic renderer module:

 - Baked Renderer
 - Dynamic Renderer
 - Dynamic Text Renderer

They all have different advantages/disadvantages, as well as different types of graphics and features they support.

Support Info
------------
A rendering method is under no obligation to implement support for any feature or graphic type.  In fact, a renderer must explicitly specify which features, graphics, and actions it supports.  The relevant interfaces are detailed here:

 - `ISupportsFeature<T>` - A renderer must implement this interface in order to specify that it is able to render a specific feature.  The interface also includes a method so that a renderer can conditionally enable or disable support.  For example, a renderer might support a *single* texture feature, but no more than that.
 - `ISupportsAddRemove` - A renderer must implement this interface in order to specify that it supports having graphics added and removed from it at runtime.  If this interface is not implemented, you will be unable to add or remove graphics from a group that uses that rendering method.
 - `IsValidGraphic<T>` - A renderer must implement this abstract method to specify whether or not a given graphic is a valid graphic type for this rendering method.  Note that this function takes no arguments, and so a graphic is not able to be conditionally accepted or rejected from a graphic based on conditions other than its type.

Mesh Renderers
--------------
There are two rendering methods that support rendering mesh graphics.  They are the baked renderer, and the dynamic renderer.  Even though they are different renderers, they share a lot of the same features:

 - You can specify which mesh attributes are included in your mesh.  This includes the uv channels 0 to 3, vertex normal, and vertex colors.
 - If you specify vertex colors, you can also specify a global tint that is applied to all of the vertex colors in the entire group.
 - You can specify the visual layer that the graphics are displayed on.  **NOTE** that all graphics will be displayed on that layer, regardless of what the layer of the gameObject the graphic is on actually is.  Conceptually you can think of this as the visual representation being separated from the game object representation.
 - You can specify the atlas settings used.  For more information, visit the **atlasing** section.

Baked Renderer
--------------
The Baked Renderer is one of two pre-packaged renderers that supports rendering mesh graphics.  It is the sibling component to the Dynamic Renderer.  The baked renderer has a number of specific advantages:

 - All graphics attached to the group are all drawn together in a *single draw call*.
 - No runtime overhead for dynamic batching or runtime mesh generation.
 - Supports optimizations based on whether or not you expect your graphics to move around or not.
 - Supports creating a 'proxy' game object that hosts the single mesh used to display the graphics, rather than drawing the meshes with Graphics.DrawMesh().

The baked renderer also has a number of specific limitations:
 - Currently runtime rotation or scaling is not supported by the renderer, only translation.
 - Runtime sorting of graphics relative to each other is not supported, and so transparent shaders might show artifacts in specific cases.
 - Does *not* support adding or removing graphics at runtime.
 - Does not support culling graphics on a per-graphic basis.  All graphics are always drawn.

Internally, the baked renderer functions by baking all of the graphics into a single mesh, which can always be drawn with a single draw call.  This is a very efficient way to render a group of graphics if you can be sure that the general form of the group is not changing at runtime.

Dynamic Renderer
----------------
The Dynamic Renderer is the second of the two pre-packaged renderers that supports rendering mesh graphics.  It is the sibling component to the Baked Renderer.  The dynamic renderer has a number of specific advantages:

 - All graphics attached to the group are all drawn together with the same *material*.  This gives the objects the best possible chance to be dynamically batched together, but other scene settings might still prevent them from being batched.
 - Full translation/rotation/scaling is always supported.
 - Adding and removing graphics at runtime is supported.
 - Changing the mesh of a graphic is supported (although it does require a rebake of the mesh, which is not the cheapest)
 - Graphics are correctly sorted to allow for transparency effects.
 - Graphics are correctly culled on a per-graphic case.

The dynamic renderer also has a number of specific limitations:
 - It is a lot harder to guarantee that the entire group is drawn in one draw call due to the difficulty of predicting when dynamic batching will take effect.
 - It requires a more expensive shader than the Baked Renderer.

The dynamic renderer can be considered the 'fallback' from the Baked Renderer due to it's higher cost.  If possible, you should always try to use the baked renderer, but if you need a feature from the dynamic renderer, it can be easy to switch.  Also always remember that if you only need a feature for a single graphic in your scene, you can always use a different group for that single graphic.

Atlasing
--------
Both the dynamic and baked rendering methods utilize an atlasing strategy to allow each graphic to have an arbitrary number of texture features attached to it.  When multiple graphics each use different textures, all of the textures are copied into an 'atlas', which is a large texture which contains multiple textures inside of it in different places.  Each graphic has its uvs remapped to point into this atlas instead of the original texture, giving the appearance that each graphic is using a different texture.

There will always be a limit to the number of textures you can include in a graphic group because of the limit to how big an atlas can be.  The maximum texture size supported in unity is 8192 (and it is smaller on some platforms!) and so the total amount of texture data cannot exceed 8192x8192 pixels.

Since atlas generation can be an expensive process, it is not re-generated automatically.  When using a rendering method that supports atlasing, you will see a little button pop up in the inspector called 'Refresh Atlas', which will trigger a rebuild of all atlases.  This button will turn yellow if the system has detected that the atlas is not up-to-date.  A button will also appear on the graphics themselves that will allow you to refresh the atlas without needing to go visit the renderer component.

Each renderer that supports atlasing will have a specific section where you can specify different settings that control how the atlas is built:

 - `Border` - How much pixels of empty space to put between each texture when they are placed into the atlas.  The empty space makes not guarantees about what color it is!
 - `Padding` - How many pixels each texture should be expanded by before being placed into the atlas.  When a texture is padded, extra pixels are chosen based on the wrap mode of that particular texture.  Useful when you are seeing seams due to filtering around the edges of your uvs.
 - `Mip map` - Should the atlas also contain mip maps?  These are recalculated when the atlas is generated and not based on the mip maps of the textures themselves.
 - `Filter mode` - What the filter mode of the atlas texture should be.  This will affect all graphics!
 - `Format` - The format the atlas should be stored in.  Uncompressed RGBA by default.
 - `Max atlas size` - The maximum size the atlas can be in pixels.  You can lower this to cause automatic downscaling!
 - `Extra textures` - You can place textures into this array to force them to always be included in the atlas, even if they are not referenced by any graphic.  Useful when spawning in graphics at runtime.

**Note** that an atlas cannot be built at runtime, so even if a renderer supports adding and removing graphics at runtime, if a texture referenced by a spawned graphic is not present in the atlas, it will not display properly!  You can fix this issue by using the 'Extra textures' field in the atlas settings to force the texture to always be included in the atlas.

Dynamic Text Renderer
---------------------
The Dynamic Text Renderer is the only included rendering method that is able to render text components.  It is a fairly simple wrapper around the built-in dynamic font system that unity has, and uses strategies similar to the dynamic renderer to render the generated font meshes.  Because it uses the built-in font system, it is limited to only displaying fonts that are supported by Unity's system, and can't handle any kind of special effects like outlines or bevel.  The dynamic text renderer also currently has no support for any additional features.

The renderer has a number of settings that control how the text is viewed:

 - `Font` - All graphics that are attached to this renderer all use this same font.
 - `Dynamic Pixels Per Unit`- Changing this value will change the resolution of the texture used for each character without actually changing the size of the text.  Turn this up if your text looks too blurry, and turn it down if they look too sharp or aliased.
 - `Use color` - Should the internal generated mesh contain vertex colors?  Will use the colors set on the text graphic.
 - `Scale` - You can use this to add a scaling factor to every text graphic attached.  This is not the same as scaling the transform, as it still obeys wrapping and layout rules.
 