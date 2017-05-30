The Leap Graphic is the base class for everything that can be displayed in the Graphic Renderer system.  The Leap Graphic class is abstract and contains no actual display information itself.  It is mostly focused on lifecycle and management systems such as:

 - Which group the graphic is currently attached to (if any)
 - All feature data currently attached to the graphic.
 - What the preferred rendering type of the graphic is.
 - What space anchor the graphic is attached to (if any)
 - What space transformer should be used to transform this object (if any)

For more information about spaces/space anchors/space transformers, visit the **Curved Space Section**.

The Leap Graphic class also provides you with callbacks that you can hook into to be able to know whenever:

 - The graphic is attached to a group.
 - The graphic is detached from a group.

Leap Mesh Graphic Base
-------------
The Mesh Graphic Base is the abstract base class for all graphics that represent themselves with a mesh object.  It provides a very simple interface to provide mesh data to whatever rendering method is trying to render it.  Each of these values is a property that can be assigned to by an implementing class to create different behavior.

 - `vertex color` - A color that can tint the existing vertex colors of the provided mesh.  If the mesh has no vertex colors at all, this color can be used as a substitute.
 - `mesh` - The mesh object that represents this graphic.  It must use triangle topology, and can contain uvs, colors, or normals in addition to its normal vertex/triangle information.
 - `remappableChannels` - Used only for texture atlasing.  When atlasing a texture the uv channels are automatically remapped to point to the correct location in the atlas.  Only uv channels present in this mask will be remapped.

There is a single abstract method, named RefreshMeshData.  This method is called by a rendering method to make sure that the vertex color, mesh, and remappable channel properties are up to date and correctly reflect the state of the graphic.  RefreshMeshData would be the callback to implement if you wanted to create a procedural mesh graphic.

Leap Mesh Graphic
----------
The LeapMeshGraphic component is the trivial implementation of the LeapMeshGraphicBase api.  It simply provides a field for each property to allow the user to directly set the values themselves.  You can drag your own mesh into the mesh slot, and directly specify which uv channels you want to allow to be remapped.

The usage of LeapMeshGraphic closely mirrors the usage of the MeshFilter/MeshRenderer workflow in the normal Unity rendering system.

Leap Panel Graphic
----------
The LeapPanelGraphic component is a simple example of a procedural mesh graphic implementation of the LeapMeshGraphicBase api.  The graphic describes a 2D panel of an arbitrary dimension and resolution.  The panel also supports nine slicing if there is a sprite feature attached to this graphic.

The Panel Graphic has two different ways you can specify the resolution of the panel:
 - `Vertices mode` - The user can specify the exact number of extra vertices to use in the creation of this panel.  Horizontal and vertical resolution can be specified independantly.
 - `VerticesPerRectilinearMeter mode` - The user can specify a number of vertices to use as a function of the dimensions of the panel.  This option makes it easy to provide a constant density of vertices that is independent from the dimension of the panel.

The panel also supports being attached to a gameObject with a RectTransform, in which case its dimension will be driven by the rect transform instead of by an explicit size property. 

Leap Sprite Graphic
-----------
The LeapSpriteGraphic is another simple example of a procedural mesh graphic implementation.  The sprite graphic simply uses the custom sprite mesh from an attached sprite feature.  This allows the user to easilly take advantage of non-rectangular sprite meshes automatically.

Leap Text Graphic
----------
The LeapTextGraphic is the only graphic included in the default Graphic Renderer package that is not a mesh graphic.  Currently the dynamic text renderer is the only rendering method that is capable of drawing the leap text graphic.

The leap text graphic is designed to closely mirror the usage of the built-in Text component in the unity UGUI system.  It contains all of the basic properties needed to display text in a 2d plane:

 - `Text` - The text string itself that should be displayed.
 - `Font Style` - The style of font that the text should be displayed with.
 - `Font Size` - The size of font that should be used to display this text.
 - `Line Spacing` - The amount of space that should be between each horizontal line.  By default, the value is 1, which is an abstract value that is not related to actual world units.
 - `Horizontal Alignment` - The horizontal alignment of the text, which can either be left, center, or right alignment.
 - `Vertical Alignment` - The vertical alignment of the text, which can either be bottom, middle, or top.
 - `Color` - The color of the text, which is black by default.











