### The Interaction Engine requires Unity 5.6 or later.

## Import Core and the Interaction Engine into your Unity project

- Download the latest Core package from [our developer site][devsite].
- Download the latest Interaction Engine package from [our developer site][devsite].
- Import both packages. To import a `.unitypackage` file, double-click on it while your project is open, or go to `Assets -> Import Package...` and choose the package.
- If you see errors, make sure your project has the latest version of Core (one section up), and that your project was opened using Unity 5.6 or later.

## Get to know your VR camera rig

The structure of a VR camera rig when using the Interaction Engine will generally look something like this in your Scene Hierarchy:
```
- VR Camera Rig  // no parent object, a child only of the 'root' of your scene hierarchy
  |
  |- VR Camera Object  // child of the rig object, this has the Camera component
  |
  |- Interaction Manager  // Have to have this in order for interactions to work!
  |  |- Interaction Hand (Left)   // Interaction controllers must be children
  |  '- Interaction Hand (Right)  // of their Interaction Manager.
  |
  '- Other Player-centric scripts will usually be sibling objects of the VR Camera
     Object, e.g. Leap's "AttachmentHands" script
```

If you're looking to add a VR camera rig to your scene, you can follow these steps:
- Open a new scene and delete the `Main Camera` object. (We'll set up our own.)
- Drag the LeapCameraRig prefab into your scene: `LeapMotion/Core/Prefabs`.
- Drag the Interaction Manager prefab into your camera rig: `LeapMotion/Modules/Interaction/Prefabs`

It is possible to use a custom camera rig in combination with Leap Motion. If you'd like to use something other than the LeapCameraRig prefab, you should make sure you have a camera tagged MainCamera in your scene, and that it has children with the same components and linkages that you can find beneath the Camera object in the LeapCameraRig prefab.

Generally it's a good idea to keep your scene organized. At Leap, we tend to put player-centric scripts in GameObjects as siblings of the Main Camera object. For example, the AttachmentHands script offers a convenient way to attach arbitrary objects to any of the joints in a Leap hand representation, and it belongs in such a sibling GameObject. To create AttachmentHands for use in your scene, you would:
- Create a new GameObject in your scene
- Rename it `Attachment Hands`
- Drag it into the Rig object so that it sits beneath your Rig object
- Add the AttachmentHands script to it: drag the `LeapMotion/Core/Scripts/Attachments/AttachmentHands.cs` script onto the object, or use the AddComponent menu with the object selected and type `AttachmentHands`


# Play through the examples

The examples folder (`LeapMotion/Modules/Interaction/Examples`) contains a series of six example scenes that build on each other and demonstrate each feature of the Interaction Engine.

Examples 1 through 5 can be played using Leap hands via the Leap Motion Controller or using any VR controller that Unity provides built-in support for, such as Oculus Touch controllers or Vive controllers. Example 6 is designed to work for Leap hands only for the sake of scene simplicity, but it may be converted to work with InteractionVRController components instead of InteractionHand components -- an exercise left for the reader!

## Example 1: Interaction Objects 101

![][InteractionObjectsExample]

The Interaction Objects example shows the default behavior of interaction objects when they first receive their InteractionBehaviour component.

Reach out with your hands or your VR controller and play around with the objects in front of you to get a sense of how the default physics of interaction objects feels. In particular, you should notice that objects don't jitter or explode, even if you attempt to crush them or pull on the constrained objects in various directions.

On the right side of this scene are floating objects that have been marked **kinematic** and that have `ignoreGrasping` and `ignoreContact` set to `true` on their InteractionBehaviours. These objects have a simple script attached to them that causes them to glow when hands are nearby -- but due to their interaction settings, they will only receive hover information, and cannot be grasped. Note that Rigidbodies collide against these objects even though they have `ignoreContact` set to true -- this setting applies only against interaction controllers, not for arbitrary Rigidbodies.

## Example 2: Basic UI in the Interaction Engine

![][BasicUIExample]

Interacting with interface elements is a very particular _kind_ of interaction, but in VR, we find these interactions to make the most sense to users when they are provided physical metaphors and familiar mechanisms. Thus, we've built a small set of fine-tuned InteractionBehaviours (that will continue to grow!) that deal with this extremely common use-case: The InteractionButton, and the InteractionSlider.

Try manipulating this interface in various ways, including ways that it doesn't expect to be used. You should find that even clumsy users will be able to push only one button at a time: Fundamentally, **user interfaces in the Interaction Engine only allow the 'primary hovered' interaction object to be manipulated or triggered at any one time**. This is a soft constraint; primary hover data is exposed through the InteractionBehaviour API for any and all interaction objects for which **hovering** is enabled, and the InteractionButton script enforces the constraint by disabling contact when it is not 'the primary hover' of an interaction controller.

## Example 3: Interaction Callbacks for Handle-type Interfaces

![][InteractionCallbacksExample]

The Interaction Callbacks example features a set of interaction objects that collectively form a basic Transform Tool the user may use at runtime to manipulate the position and rotation of an object. These interaction objects ignore contact, reacting only to grasping controllers and controller proximity through hovering. Instead of allowing themselves to be moved directly by grasping hands, these objects report information to their managing TransformTool object, which orchestrates the overall motion of the target object and each handle at the end of every frame.

## Example 4: Attaching Interfaces to the User's Hand

![][HandUIExample]

Simple applications may want to place an interface directly attached to the user's hands so core functionalities are always within arm's reach. This example demonstrates that concept by animating one such interface into view when the user looks at their own palm (or the belly of their VR controller; this may be better mapped to a VR controller button!).

## Example 5: Building on Interaction Objects with Anchors

![][AnchorsExample]

The AnchorableBehaviour, Anchor, and AnchorGroup components constitute an optional set of scripts that are included with the Interaction Engine that build on the basic interactivity afforded by interaction objects. This example demonstrates all three of these components. AnchorableBehaviours integrate well with InteractionBehaviour components (they are designed to sit on the same GameObject) and allow an interaction object to be placed in Anchor points that can be defined anywhere in your scene.

## Example 6: Dynamic Interfaces: Interaction Objects, AttachmentHands, and Anchors

![][DynamicUIExample]

InteractionButtons and InteractionSliders are useful on their own, but they become truly powerful tools in your UI toolkit when combined with Anchors, and Core utilities like the AttachmentHands and the Tween library to allow the user to carry around entire physical interfaces on their person in VR. This example combines all of these components to demonstrate using the Interaction Engine to build a set of portable VR interfaces.

# What now?

Take a look at our tips for [[scripting using interaction objects | Scripting-Interaction-Objects]] if you're ready to start coding but aren't sure about the InteractionBehaviour API or if you don't feel familiar with the nuances of working with Unity's physics engine.

[devsite]: https://developer.leapmotion.com/unity

[InteractionObjectsExample]: http://oi164.photobucket.com/albums/u33/omegakyogre/InteractionObjects_zpswr3mbeuy.gif
[BasicUIExample]: http://oi164.photobucket.com/albums/u33/omegakyogre/BasicUIExample_zpsvu8ow9od.gif
[InteractionCallbacksExample]: https://lh5.googleusercontent.com/Z6nUSUn8ExSYOzEsjXgaU7n4f8dHTJM_PcBRAmZm9TavwRE-K1_Jh61iCYZU-fsxU5uEW_xj3NEp1Yc=w1517-h811
[HandUIExample]: https://lh3.googleusercontent.com/gQQ_DbL7bNsywT8pbxJmZP3Jt7LDKLV2kmmPwmeVvHVRmmLTY6lVlNT09f6g9KCdxtQWIQbrOnV_CjY=w1517-h811
[AnchorsExample]: https://lh4.googleusercontent.com/eeKHg97VSGpE-H9E-k1FuwrQKzr8t3iMAc9-i89aF5x3CAKFj-PaSzV0KnfZ_9he7xlFXaazCfPMHBg=w1517-h811
[DynamicUIExample]: https://lh3.googleusercontent.com/4UfF3JyzaMQnQ8tYheMFwlBsuIz1lNzxgUj82pWuUq2ScKpr8tY0n4UuebulshyhvGrAz2ArMwKCph4=w1517-h811