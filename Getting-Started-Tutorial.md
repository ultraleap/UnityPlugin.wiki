This getting started document aims to give you a basic understanding of how to use the graphic renderer.  To start, you want to create a new empty gameObject in your hierarchy, and attach the LeapGraphicRenderer component onto it.  The LeapGraphicRenderer is the main component that will manage all graphics that are attached to it.  Press the 'New Group' button and create a new Baked group.  This will create a new group that is capable of rendering graphics!  Because we selected the 'Baked' option when creating a new group, this group will use the Baked rendering method.  The group will show you all of the different options of the rendering method, as well as a list at the bottom to add features:

![][Tutorial_CreatingBakedRenderer]

Now that we have a group, let's add some graphics to render!  Create a new empty gameObject as a child of the renderer object.  Then, add the LeapMeshGraphic component to it.  Assign a mesh (I like the cube to start!) to the mesh field.  Right away, you should see the cube appear in the scene view and the game view!

![][Tutorial_AddCubeMeshGraphic]

You will notice that the cube is pure white!  You can change the vertex color of the mesh to tint it a certain color, but otherwise it remains a solid color.  This is because all renderers default to using an unlit shader, which does not interact with the lighting in unity.

Head back to the graphic renderer and notice the section at the bottom of the interface named `Graphic Features`.  Press the `+` button to add a new feature, and select the `Texture` option from the dropdown.  You will see a new element has been added to the list!

![][Tutorial_AddingATextureFeature]

We have just given our graphics the ability to wrap textures onto their surface.  Head back to the graphic and notice that a property field has appeared that allows you to assign a texture to it.  Go ahead and choose a texture you want to assign to your mesh.  Once you do, you should see a button appear that says `Refresh Atlas`.  The same button exists on the graphic renderer as well.  Pressing this button updates all of the textures used by the graphic renderer, which is necessary to observe any texture-related changes.  Press the button now and see your texture mapped onto the graphic!

![][Tutorial_AddingATexture]

At this point, you can create a bunch of different mesh graphics, each with a different mesh and a different texture.  

![][Tutorial_LotsOfGraphics]

The power of the graphic renderer, is that all of these objects are all drawn in *a single draw call*.  The renderer automatically combines the meshes into a single mesh, and atlases the textures so that they can all be drawn at once!  The workflow for you remains focused on graphics as an individual entity however, instead of part of a group, which allows for a much more intuitive workflow.

Now, you might have noticed that when you have the vertex colors to have a non-opaque alpha, or when using textures that have transparent portions, that they do not render as transparent.  This is due to a specific limitation of the baked rendering method.  However, there is another rendering method besides baked!

Head back to your graphic renderer and click the `New Group` button again, and this time select the `Dynamic` option.  This will create an entirely new group!  This group is *separate* from the baked renderer, and as you can see, it has no elements attached to it yet!

![][Tutorial_CreateDynamicRenderer]

Head over to one of your graphics, and notice the button in the top right of the script.  It should say baked currently.  Click on that button and select Dynamic from the dropdown.  This action changes which group that graphic is attached to, from the baked group to the dynamic group.  You may need to press the 'Refresh Atlas' button again, but once you do, you should see transparency effects begin to work for that object!

![][Tutorial_MoveToDynamicGroup]

This shows how it is possible for there to be multiple different rendering groups, even within the same hierarchy.  This allows you to group graphics by which features they need, whether that be textures, vertex colors, or transparency!

[Tutorial_CreatingBakedRenderer]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_CreatingBakedRenderer.gif
[Tutorial_AddCubeMeshGraphic]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_AddCubeMeshGraphic.gif
[Tutorial_AddingATextureFeature]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_AddingATextureFeature.gif
[Tutorial_AddingATexture]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_AddingATexture.gif
[Tutorial_LotsOfGraphics]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_LotsOfGraphics.gif
[Tutorial_CreateDynamicRenderer]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_CreateDynamicRenderer.gif
[Tutorial_MoveToDynamicGroup]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/Tutorial_MoveToDynamicGroup.gif