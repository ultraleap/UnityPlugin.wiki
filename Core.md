## What's in it?

- **The minimum assets necessary to get Leap hand data into your Unity project.**
  The plugins we package in Core handle all the work of talking to the Leap service running on your platform and providing hand data to your application.

- **A small set of prefabs to get you prototyping with a VR rig and Leap hands right away.**
  Create a new scene and drag in the LMHeadMountedRig prefab to have a working VR rig and Leap hands right away, or drag in the LeapHandController prefab to work with a desktop-mounted Leap Motion Controller.

- **Lightweight utilities for a better Unity development experience, VR or otherwise.**
  These utilities support our Modules and, optionally, your own application: It contains a garbageless LINQ implementation, common data structures, and a simple tweening library, to name a few of the included utilities. Utilizing non-allocating libraries is crucial for VR development, where garbage collection means dropping frames and sickening your users; so our libraries generally eschew implicit allocation in any form.

## Setting up your development environment

Our [developer SDK][devsdk] includes the installer that can get a Leap service running on your platform. You'll need a Leap service to handle the communication between your Leap Motion Controller, your development machine, and your application.

You'll need **Unity 5.5 or later** to use our Core Assets. _However, if you're intending to use the Interaction Engine, it relies on physics features that are only present in **Unity 5.6 or later**._

Of course, you'll also need the Core package and any Modules you'd like to use imported into your Unity project! Refer to our [[Getting Started with Unity Modules | Home]] guide if you're not sure how to do this.

If you've gone through the setup process but you aren't seeing hands in your application after adding the LeapHandController prefab or the LMHeadMountedRig prefab to your scene, be sure to check out our [[troubleshooting steps | Home#troubleshooting]].

### Developing for VR

The **LMHeadMountedRig** prefab is a ready-made VR rig to get you started building a VR application. If your application necessitates adding Leap support to an existing VR rig or otherwise requires heavy customization, check out our guide for [[Building a Custom VR Rig | Building-a-Custom-VR-Rig]] to understand what Leap requires in a camera rig.

## The core Leap components

- **LeapServiceProvider** is the class that communicates with the Leap service running on your platform and provides Frame objects containing Leap hands to your application. You can query a LeapServiceProvider for hands, but the recommended workflow is either to use the LeapHandController and HandPool classes (which instantiate hands based on Frame data from a LeapServiceProvider automatically) or subscribe to the LeapServiceProvider's OnUpdateFrame or OnFixedFrame events, which provide Frame objects.

- **LeapHandController** takes Frame data provided from the LeapServiceProvider and creates or updates hand models based on hands that persist from frame-to-frame.

- **HandPool**

## The core Leap hands

- **Rigged Hands**

- **Attachment Hands**

- **Capsule Hands**

### Custom hands

## Choose your adventure

- **[[Core Hand Utilities | Core-Hand-Utilities]]**

- **[[Useful Utilities in Core | Useful-Utilities-in-Core]]**

[devsdk]: https://developer.leapmotion.com/get-started/ "Get Started with the Leap Motion SDK"