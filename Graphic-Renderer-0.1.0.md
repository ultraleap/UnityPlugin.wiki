# The Leap Graphic Renderer #

Table Of Contents
----------
 - Overview (This document)
   - Introduction
   - High Level Concept/Features
   - The Leap Graphic
   - The Rendering Method
   - Graphical Features
   - The Graphic Renderer component and Graphic Groups
 - Example Tutorial
 - Graphics
   - LeapMeshGraphicBase
     - LeapMeshGraphic
     - LeapPanelGraphic
     - LeapSpriteGraphic
   - LeapTextGraphic
 - Graphical Features 
   - Texture Feature
   - Sprite Feature
   - Runtime Tint
   - Blend Shape
   - Custom Channels
 - Rendering Methods
   - Add/Remove Support
   - Baked Renderer
   - Dynamic Renderer
   - Dynamic Text Renderer
   - Atlasing
 - Curved Spaces
   - Cylindrical Space
   - Spherical Space
 - Support Info
 - Writing Custom Shaders



Introduction
-------

There are a large number of graphical effects that one uses while creating applications.  You might want to allow an amulet to glow with magical runes, or give a button a specific *squish* effect that happens when you press it, or simply change the color of a handle when the user moves their hand close to it.  The implementation of these effects is usually fairly straightforward (releative to the complexity of the effect of course!).  You might use an emissive mask, a special vertex displacement shader, or simply change the color of the material you are using to render the object.

However, most of the time you want to apply these effects to multiple objects, not just one!  *Each* of your handles should change their color when you get close to them, not just one!  Well that isn't too hard, but there is one thing that becomes difficult.  How do I assign different colors to different objects, but still draw them all in one draw call?  I must use a different material for each object, because each object is going to have a different color property.  And when objects have different materials, they are never drawn with the same draw call.  (Note that even when you assign the same material to two different objects, the act of calling renderer.material automatically duplicates the material, resulting in them using different materials and not being drawn in one draw call).

The Leap Graphic Renderer takes a step back and notices a property of this situation.  When we have a bunch of levers, and we want to change the color of them, we are dealing with a situation where *most* of the data shared between the levers are the same.  They use the same shader, they are all normal mapped, they all use the same texture, and they might even use the same mesh!  It seems like a shame that despite all of these similarities, the simple fact that one lever has a different color causes any kind of draw call batching or optimization to be thrown out the window.  Fundamentally, we have a collection of objects that are very similar, with only slight differences between them.

**The Leap Graphic Renderer aims to be a system that allows you to treat a collection of objects as a *group*, instead of as individual and independant objects**.  By treating a collection of objects as a group, we are suddenly able to apply a lot more optimizations and features than we could do by treating them as individuals.

High Level Concepts/Features
----------------

The Leap Graphic Renderer:
 * Describes an abstract concept of a graphic as something that you can see.
 * Allows you to organize graphics into groups based on their similarities.
 * Allows you to modularly add features to your graphics, based on what you want them to be able to do.
 * Allows you to choose a strategy to render your graphics based on what kinds of optimizations/features you need.
 * Allows you to take advantage of the global nature of the data to apply global effects to every graphic in a group.

That might be a a lot to parse, but we are going to go deep into each section and describe exactly what each means!  First, we will start with the basic concept of what a "Graphic" means to the Leap Graphic Renderer.

The Leap Graphic
---------

A Leap Graphic defines an abstract concept of something that can be seen by the user.  A leap graphic has no notion of *how* to display itself, it is simply a collection of data and descriptions that descibe something that should be visible to the users.  The most obvious example of something that can be displayed is a mesh, and there is a dedicated tree of graphics that are responsible for rendering meshes:

- `LeapMeshGraphicBase`: The base class for defining any graphic that can be represented with triangles/vertices/uvs/ect...
- `LeapMeshGraphic`: The trivial implementation that allows a user to drag in the mesh they want to display.
- `LeapPanelGraphic`:  A procedural mesh graphic that creates 2d panels of variable size and resolution.
- `LeapSpriteGraphic`:  A procedural mesh graphic that allows you to use the mesh of a non-rectangular sprite.

But there is more that you can display besides meshes!  The one other type of graphic packaged into the graphic renderer is the text graphic.  Text is something that can be displayed to the user, and the text graphic describes all of the different settings that one might want to change or control, but again does not concern itself with *how* the text winds up on the screen.

So if graphics do not concern themsevles, how do they actually get rendered to the screen?  The answer lies within Rendering Methods!

The Rendering Method
-----------
Simply put, a rendering method is a piece of code that takes a list of graphics and decides how best to get those objects rendered as pixels on your screen.  A rendering method can take any aproach it wants.  There is nothing that says that a rendering method must display a mesh graphic by uploading those vertices and triangles to the gpu.  A voxel rendering method might instead decide to voxelize the mesh first, and then display it using a custom voxel rendering system.  

On a more simplisitic note, the main reason for rendering methods is because there are different optimization strategies that one can use to render the same concent, and these strategies have different benefits and tradeoffs.  Certain strategies might be unable to support certain features altogether!  There are three rendering methods pre-packaged with the Leap Graphic Renderer:

1) `The Baked Renderer`:  This rendering method is able to draw mesh graphics only!  It's strategy is to bake all of the graphics into a single mesh so that they all can be drawn with a single draw call.  For more information on the baked renderer, check out the Baked Renderer section!

2) `The Dynamic Renderer`:  This rendering method is also only able to draw mesh graphics.  It's strategy is to do some custom mesh manipulation to ensure that all graphics can be drawn with the same material no matter what, and tries to ensure that all graphics can be automatically batched by Unity's dynamic batching.  For more information, check out the Dynamic Renderer section!

3) `The Dynamic Text Renderer`:  This rendering method is only able to draw text graphics.  It's strategy is simply to use Unity's built-in dynamic font generation to create meshes that represent the text that needs to be displayed.  For more information, check out the Text Renderer section!

Note that the power of the rendering method lies within the fact that it can look at *all* graphics at once, which allows it to perform optimizations that would otherwise be difficult (or impossible) to do without that information.

Graphical Features
----------
Graphics can describe the base representation of an object, but they don't tell the whole story.  What if I want to change the color of an object at runtime, how would one go about that?  The solution is a concept called Graphical Features.  A feature describes a specific functionality that can be added to a graphic to change the way it behaves.  Each feature has the following two pieces:

  1) The feature itself, which is a global concept that affects all objects being rendered by a rendering method.
  2) The per-graphic feature **data**, which is a per-graphic concept that affects only a single graphic.
  
Let's look at a simple example, a texture feature!  A texture feature allows each graphic to have a texture assigned to it.  That texture object is the per-graphic feature **data**.  The texture is assigned directly to a graphic, and only affects the graphic it is assigned to.  The texture **feature** itself will have a global concept of a channel name, which would be something like _MainTex, and a uv channel, which could be something like uv0.  

Here is a basic list of all existing graphical features:
 * `Runtime tint`:  Allows you to change the color of a graphic at runtime.
 * `Texture`: Allows you to assign a texture to a graphic.
 * `Sprite`: Allows you to assign a sprite to a graphic.
 * `Blend Shape`: Allows you to warp the shape of the object at runtime.
 * `Custom Channels`:  Allows you to specify arbitrary data at runtime.  These are more complicated, for more information check out the "Custom Channels" section.

One important thing to note!  Like graphics, a feature is a very abstract concept in that it does not describe *how* the feature is implemented!  It is just a description of an effect that is desired.  A runtime tint feature does not have any notion of shaders or uploading data to the gpu, it is simply a structure to specify that a graphic can have a color assigned to it, that that color can change at runtime, and that this color should apply a multiplicative tint to the color of the object.  Once again, it is the responsibility of the rendering method to decide how best to implement the feature.

The Graphic Renderer component and Graphic Groups
-------------------------------------------------
The Graphic Renderer component is the center for everything graphically related.  It is the 'manager' component if you will, and controlls all graphics that are childed to it.  Each Graphic Renderer can have a number of different Groups.  For a graphic to be displayed, it must be attached to a group.  A group has the following information:

 - The rendering method used to display all attached groups.
 - Allows you to configure the rendering method.
 - The features to be attached to the graphics that are a part of this group.
 - Allows you to configure the attached features.

You can have as many groups as you want, and each group can have a different feature set and rendering method.  This is to allow different types of graphics to easilly live in the same hierarchy next to each other.  A simple example is when you want to have a panel with text on it.  The panel could be rendered using a mesh graphic rendered using a baked renderer, and the text could be rendered using a text graphic attached to a text renderer.

A simple interface on the graphic itself can show you if a graphic is currently attached to a group, and allow you to easily change which group it is attached to.  You can give each group a different name to make it easier to find and locate which group you want.