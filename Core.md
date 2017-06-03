## What's in it?

- **The minimum assets necessary to get Leap hand data into your Unity project.**
  The plugins we package in Core handle all the work of talking to the Leap service running on your platform and providing hand data to your application.

- **A small set of prefabs to get you prototyping with a VR rig and Leap hands right away.**
  Create a new scene and drag in the LMHeadMountedRig prefab to have a working VR rig and Leap hands right away, or drag in the LeapHandController prefab to work with a desktop-mounted Leap Motion Controller.

- **Lightweight utilities for a better Unity development experience, VR or otherwise.**
  These utilities support our Modules and, optionally, your own application: It contains a garbageless LINQ implementation, common data structures, a simple tweening library, and more! Utilizing non-allocating libraries is crucial for VR development, where garbage collection means dropping frames and sickening your users; so our libraries generally eschew implicit allocation in any form.

## Setting up your development environment

Our [developer SDK][devsdk] includes the installer that can get a Leap service running on your platform. You'll need a Leap service to handle the communication between your Leap Motion Controller, your development machine, and your application.

You'll need **Unity 5.5 or later** to use our Core Assets. _However, if you're intending to use the Interaction Engine, it relies on physics features that are only present in **Unity 5.6 or later**._

Of course, you'll also need the Core package and any Modules you'd like to use imported into your Unity project! Refer to our [[Getting Started with Unity Modules | Home]] guide if you're not sure how to do this.

## The prefabs will get you started

The fastest way to get Hands in your Unity environment is to use the **LMHeadMountedRig** prefab (for VR/AR applications) or the **LeapHandController** prefab (for non-VR/AR applications).

If you've gone through the setup process but you aren't seeing hands in your application after adding the LeapHandController prefab or the LMHeadMountedRig prefab to your scene, be sure to check out our [[troubleshooting steps | Home#troubleshooting]].

## The core Leap components

- **LeapServiceProvider** is the class that communicates with the Leap service running on your platform and provides Frame objects containing Leap hands to your application. You can query a LeapServiceProvider for hands, but the recommended workflow is either to use the LeapHandController and HandPool classes (which instantiate hands based on Frame data from a LeapServiceProvider automatically) or subscribe to the LeapServiceProvider's OnUpdateFrame or OnFixedFrame events, which provide Frame objects.

- **LeapHandController** takes Frame data provided from the LeapServiceProvider and creates or updates hand models based on hands that persist from frame-to-frame. It requires a HandPool on the same GameObject to function.

- **HandPool** implements a pool of Hand data objects. It is used by the LeapHandController to re-use data objects as hands enter and exit the frame. In order for the HandPool to function, you must add groups to the Model Pool array -- one for every pair of graphical IHandModels or HandModels you intend to use in your application (Capsule Hands and Rigged Hands, for example, are both implementations of HandModel). Simply increment the Model Pool size on the component and drag in the relevant Left and Right-hand models to the new model group.

The **LeapHandController** prefab contains all three of these components linked together on one GameObject and can get you up and running quickly with Leap hands.

### Developing for VR

![][BasicVRRig]

The **LMHeadMountedRig** prefab is a ready-made VR rig to get you started building a VR application. It consists of the following structure:

- **LMHeadMountedRig** is the root object. This is the Transform you should manipulate if you want to move your player in the VR space (but you should be wary of motion sickness). This object contains the _optional_ VRHeightOffset script by default, which offers a simple way to tune the starting height of your application depending on whether it is running on an Oculus Rift, Vive, or other headset.
  - **CenterEyeAnchor** is the Main Camera. Its local position and rotation are controlled directly by Unity's VR integration; you won't be able to move it manually (for that, you should move its parent, the LMHeadMountedRig). This GameObject also contains the EnableDepthBuffer component and the LeapVRCameraControl component.
    - Childed to the CenterEyeAnchor is the **LeapSpace** object, containing the LeapVRTemporalWarping component. This component manipulates the effective position and rotation of the LeapHandController based on the motion of the VR headset to account for temporal discrepancies between the headset's tracking updates and the controller's tracking updates.
      - In a VR rig, the **LeapHandController** rests beneath the LeapSpace object; internally, Leap hand data is understood to refer to the controller's local space, so the position of this object ultimately determines where Leap hands are spawned and rendered.
  - **HandModels** is a sibling of the CenterEyeAnchor object and is the parent object for all of your HandModels, such as Capsule Hands and Rigged Hands. These objects are automatically enabled and disabled by the LeapHandController based on the tracking state of hands in the controller's view.
  - Any other player-centric objects, such as the Attachment Hands object, can reside as children of the camera rig object.

## Leap hands: The basic set

### Rigged Hands

![][RiggedHands]

### Attachment Hands

![][AttachmentHands]

### Capsule Hands

![][CapsuleHands]

### Custom hands

## Choose your adventure

- **[[Core Hand Utilities | Core-Hand-Utilities]]**

- **[[Useful Utilities in Core | Useful-Utilities-in-Core]]**

[devsdk]: https://developer.leapmotion.com/get-started/ "Get Started with the Leap Motion SDK"
[BasicVRRig]: http://blog.leapmotion.com/wp-content/uploads/2017/06/BasicVRRig.png

[RiggedHands]: http://blog.leapmotion.com/wp-content/uploads/2017/06/RiggedHands.png
[AttachmentHands]: http://blog.leapmotion.com/wp-content/uploads/2017/06/AttachmentHands.png
[CapsuleHands]: http://blog.leapmotion.com/wp-content/uploads/2017/06/CapsuleHands.png