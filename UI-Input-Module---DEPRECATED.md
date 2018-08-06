# UI Input Module - [DEPRECATED](l)

The UI Input Module provides a simplified interface physically interacting with World Space Canvases in Unity’s UI System. This makes it possible for users to reach out and “touch” UI elements to interact with them.

This module also provides “CompressibleUI” scripts that enable UI elements to pop-up and flatten in response to touch.

![Tactile Interaction](https://i.imgur.com/kXkWie1.gif)

## Quick Start
* Set up a Leap Camera Rig normally by dragging in an LMHeadMountedRig prefab
* * from the LeapMotion/Prefabs folder
* Drag a “LeapEventSystem” prefab onto your scene 
* * from the LeapMotionModules/UIInput/Prefabs folder
* Create a Canvas object and add UI Elements to it 
* * Standard GUI elements can be added by right-clicking on the parent Canvas and selecting UI->Button/Slider/etc.
* * * The Leap UI Input Module works out-of-the-box with Unity’s uGUI system
* * Or special Leap UI Elements, which can be found in the Prefabs folder
* * * These prefabs are also compatible with mouse Interaction
* Test out your new menu in VR!


### Known Issues:

* The UI Module does not recognize Canvases that are instantiated at runtime.
* For custom UI Elements, make sure the GameObject with the “Selectable” component is the only one in its hierarchy that has “RaycastTarget” enabled.
* If building for a Google Cardboard-based SDK, make sure to use Unity v5.3.4f1 or earlier
* * Worldspace Canvas rendering is broken in Cardboard for all more recent versions of Unity, including broken for v5.4 beta.


## Designing with the UI Input Module

* **Use Big Buttons:** They’re easier to read in VR and easier to select.
* **Drop Shadows:** Use drop shadows on your UI elements to signify when they’re depressed or elevated. Shadows and shading are powerful depth cues for conveying button-state.
* **Sound Effects:** Sound effects are powerful way to signify the success or failure of an action to the user. It is important to use a sound effect upon both the initiation of an interaction and its termination. Missing sound effects on the termination of an action can leave the user feeling confused or unfulfilled.
* _**CompressibleUI**_ is a small helper utility that allows UI elements to expand and compress with respect to the surface of the canvas in response to both touch and general interaction. It can also control the opacity of drop shadows. It is a powerful tool toward increasing the dynamism of your UI elements.
* Use the prefabs as examples for setting up your own UI and components
* Use the tooltips on the Event System parameters to learn as well



***

This module also includes an experimental **Projective Interaction Mode** which allows users to interact with far-away menus by holding their hands up and pinching their cursor over a UI Element.

![Experimental Projective Interaction](https://i.imgur.com/rWvX85m.gif)

Projective interactions are disabled by default, but can be enabled in the example scene by:
* Clicking through to LeapEventSystem -> Advanced Options -> Experimental Options
* Changing Interaction Mode to “Hybrid”
* Re-Enabling the experimental menu GameObjects under the “Menus” parent GameObject in the scene.