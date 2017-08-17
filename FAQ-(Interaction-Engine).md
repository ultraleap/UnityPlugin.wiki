**This page will expand as we receive common questions on the [forums][devforums]!**

**Q: Can I translate and rotate my VR rig (player), say, on a moving ship, and still have Interaction Engine user interfaces work?**

A: Yes, we support this via code in the Interaction Manager that watches how its own Transform moves in between each FixedUpdate and translating the colliders in the player's Interaction Controllers accordingly. Refer to Example 7 (as of IE 1.1.0) to see a working implementation of this functionality! In general, make sure to:
- Translate and/or rotate the player **during FixedUpdate**, **before the InteractionManager performs its own FixedUpdate**. You can ensure your movement script occurs before the InteractionManager by setting its Script Execution Order to run before Default Time (`Edit/Project Settings/Script Execution Order`). Alternatively, an easy way to receive a callback to execute just before the Interaction Manager's FixedUpdate is to subscribe to the `interactionManager.OnPrePhysicalUpdate` event.
- Make sure the Interaction Manager moves with the player when the player is translated or rotated. The easiest way to do this is to have the Interaction Manager be a child object of your player rig object, e.g., the **LMHeadMountedRig** object.

**Q: Will the Interaction Engine work at arbitrary player scales?**

A: Currently, no. The Interaction Engine works best at "real-world" scale: **1 Unity distance unit = 1 real-world meter.** All of Leap Motion's Unity assets follow this rule, so you're fine if you keep our prefabs at unit scale. If you scale the player too far away from unit scale, certain interactions may stop functioning properly. We are working to support arbitrary interaction scales, but there is no timeline for this feature currently.

**Q: How can I effectively grasp very small objects?**

A: If you need to be able to grasp a very small object and the object's physical colliders don't produce good grasping behaviors, try adding a new primitive collider for the object, such as a SphereCollider, with a larger radius than the object itself, and with isTrigger set to true. As long as the InteractionBehaviour is not ignoring grasping, you will be able to grasp the object by this trigger volume.

However, you don't want a grasping-only trigger collider to be _too_ much larger than the object itself. In general, the larger the grasping volume is around an object, the more likely the user is to accidentally grasp objects when they don't intend to. Additionally, having overlapping grasping-only trigger colliders from multiple objects will prevent the grasp classifier from correctly picking which object to grasp.

**Q: How do I implement two-handed grasping?**

A: You can check a checkbox named 'Allow Multi Grasp' that is located on the interaction object itself to enable two-handed grasp for that object. If you want to know if there are two hands currently grasping an object, you can use the `graspingHands` property of the interaction behavior. This is a set of all hands currently grasping the object, so it will have a count of two if it's currently being grasped by two hands.

**Q: I have more questions that aren't answered here!**

A: Hop on over to the [developer forums][devforums] and we'll try to help you!

[devforums]: https://community.leapmotion.com/c/development