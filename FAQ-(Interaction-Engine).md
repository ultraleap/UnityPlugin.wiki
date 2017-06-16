**This page will expand as we receive common questions on the [forums][devforums]!**

**Q: Can I translate and rotate my VR rig (player), say, on a moving ship, and still have Interaction Engine user interfaces work?**

A: Yes, we support this via code in the Interaction Manager that watches how its own Transform moves in between each FixedUpdate and translating the colliders in the player's Interaction Controllers accordingly. In other words, you need to make sure to:
- Translate and/or rotate the player **during FixedUpdate**. So if your player rig is childed to your ship object, make sure you ship moves during FixedUpdate.
- Make sure the Interaction Manager moves with the player when the player is translated or rotated. The easiest way to do this is to have the Interaction Manager be a child object of your player rig object, e.g., the **LMHeadMountedRig** object.

**Q: How do I implement two-handed grasping?**

A: You can check a checkbox named 'Allow Multi Grasp' that is located on the interaction object itself to enable two-handed grasp for that object. If you want to know if there are two hands currently grasping an object, you can use the `graspingHands` property of the interaction behavior. This is a set of all hands currently grasping the object, so it will have a count of two if it's currently being grasped by two hands.

**Q: I have more questions that aren't answered here!**

A: Hop on over to the [developer forums][devforums] and we'll try to help you!

[devforums]: https://community.leapmotion.com/c/development