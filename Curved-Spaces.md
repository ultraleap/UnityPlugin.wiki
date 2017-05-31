Leap Spaces provide generic ways to define non-rigid warpings to objects in a hierarchy without actually moving and rotating the objects to try to get them to fit.  This can be particularly useful when you want to define a curved space for an interface and you want to be able to easily tune or modify the shape of the interface as a whole.  When dealing with curved spaces, all of your elements will remain in rectilinear space, and the space component allows you to access information about where they should *appear* to be correctly warped by the space.

The LeapSpace class it he base class that defines all types of spaces.  Currently the only included spaces are the cylindrical space and the spherical space.  The space class is designed for high performance situations, and so its API is slightly different to use.  You must always call `RebuildHierarchy` in order for the space component to become aware of creations, deletions, or other hierarchy changes that have occurred.  Once that has been rebuilt, you must call `RecalculateTransformers` to recalculate the information used to warp the objects.  At any point that an object changes its position/rotation/scale you need to call RecalculateTransformers before you can get an accurate view of where it should be warped to.  This API is designed to handle a large number of objects at once, and so for best results you should do all of your warping calculations in one place, at most once per frame.

The space component works off of behaviors that implement the `ISpaceComponent` interface.  A space component is simple an object that can be part of a space.  All space components measure their transformation into the space relative to an `anchor` they are attached to, and so the only interface provided is a getter for the attached anchor.

Anchors are concepts that are a fundamental part of the space api.  All space transformations are measured relative to an anchor.  By default, the space component is the only anchor in a hierarchy, but you can add the `LeapSpaceAnchor` component to an object to create a new space anchor that affects all space components that on, or are a child of that anchor.  The effects of an anchor are slightly difficult to explain, but can be thought of as a 're-propagation' of the space.  The anchor causes all child space components to treat the space as if the *anchor* is the center, rather than the actual space component itself.  This is mostly used to preserve sizes and make sure that distortion can be controlled.

Here we have a simple box as part of a cylindrical space.  We can see that as we move it backwards, it gets a significant stretch along the X axis due to the cylindrical warping.  

![][CurvedSpaces_01]

This can be undesirable in certain situations.  If we add a space anchor to the box, we can see that the object is still warped by the space, but because of the relative warping of the anchor, the box does not stretch.

![][CurvedSpaces_02]

Here we have another example.  There are three boxes that are all part of a cylindrical space.  As the parent of the boxes is moved along the Z axis, the boxes all move along the radial direction. 

![][CurvedSpaces_03]

If we add a space anchor to the parent, we can see that the boxes still move outwards, but now maintain their horizontal relative positions to each other thanks to the new anchor.

![][CurvedSpaces_04]

Rectilinear Space
-----------------
[Rectilinear]() space is the space you are used to working with in Unity.  When an object moves along the x,y, or z axis, it travels in a straight line at a constant rate.  When working with spaces, all of your objects will remain in this rectilinear space and you can move them in the exact same ways you have always moved them.  It is the space component that tells you where your object should *appear* based on its rectilinear position.

Cylindrical Space
-----------------
![][CurvedSpace_Cylindrical]

The cylindrical space component is one of the two space components that comes pre-packaged in UnityModules.  This component can be considered to "re-map* the X, Y and Z components of the objects rectilinear positions:

 - `X` - Becomes the *angle* around the vertical axis that the object is rotated.
 - `Y` - Is unaffected, this still moves the object in a straight line up and down.
 - `Z` - Becomes the *radius* away from the center axis that the object is placed.

When using a cylindrical space, if you move an object along the X axis in rectilinear space, it will rotate in a circle in curved space.  If you move an object along the Z axis in rectilinear space, it will move along the radial axis relative to the center of the space.

Spherical Space
---------------
![][CurvedSpace_Spherical]

The spherical space component is the other pre-packaged space component in UnityModules.  This component is very similar to the cylindrical space component, but instead of mapping the rectilinear space onto a cylinder, it maps it onto a sphere:

 - `X` - Becomes the angle around the vertical axis that defines a point on a sphere (using Euler angles)
 - `Y` - Becomes the angle around the horizontal axis that defines a point on a sphere (using Euler angles)
 - `Z` - Becomes the radius from the center that defines a point on a sphere.

Unlike the cylindrical space, the spherical space has singularities at the north and south poles where your object can be squished into a single point, or highly distorted.  See [Map Projection]() for why these singularities and distortions are unavoidable when trying to transform a rectilinear space into a spherical space.

[CurvedSpaces_01]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/CurvedSpaces_01.gif
[CurvedSpaces_02]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/CurvedSpaces_02.gif
[CurvedSpaces_03]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/CurvedSpaces_03.gif
[CurvedSpaces_04]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/CurvedSpaces_04.gif
[Rectilinear]: https://en.wikipedia.org/wiki/Regular_grid#Rectilinear_grid
[Map Projection]: https://en.wikipedia.org/wiki/Map_projection
[CurvedSpace_Cylindrical]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/CurvedSpaces_Cylindrical.gif
[CurvedSpace_Spherical]: https://github.com/leapmotion/UnityModules/blob/readme-graphic-renderer/Assets/LeapMotion/EditorResources/Documentation/CurvedSpaces_Spherical.gif