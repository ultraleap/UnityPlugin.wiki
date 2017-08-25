# Manual Leap Motion Device Alignment

Leap Motion sensors are typically mounted on the front of a VR headset.  Each type of headset will have slightly different mounting positions and tilt angle.  To account for this, we've added a special branch of our Unity Modules with some features added for aligning the Leap Motion tracking to your specific sensor mounting.  Here we've added some manual adjustment sliders to control the height, depth and tilt angle of the virtual Leap Motion device.

To access these features, use this branch of the Leap Motion UnityModules Repository:
[https://github.com/leapmotion/UnityModules/tree/feature-device-alignment-adjusments](https://github.com/leapmotion/UnityModules/tree/feature-device-alignment-adjusments)

To manually align the Leap Motion virtual device, check the Allow Manual Device Offset checkbox in the LeapVRTemporalWarping component located on the LMHeadMountedRig prefab.  These can be adjusted while running your scene in the Unity Editor.  Be sure to set values and stopping the Unity Editor playback.

![Allow Manual Device Offset Settings](http://blog.leapmotion.com/wp-content/uploads/2017/08/AllowManualDeviceOffset.png)