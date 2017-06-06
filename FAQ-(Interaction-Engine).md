**We only released recently, so this page will expand as we get to responding to questions on the [forums][devforums]!**

**Q: Can I translate and rotate my VR rig (player), say, on a moving ship, and still have Interaction Engine user interfaces work?**

A: Yes, we support this via code in the Interaction Manager that watches how its own Transform moves in between each FixedUpdate and translating the colliders in the player's Interaction Controllers accordingly. In other words, you need to make sure to:
- Translate and/or rotate the player **during FixedUpdate**. So if your player rig is childed to your ship object, make sure you ship moves during FixedUpdate.
- Make sure the Interaction Manager moves with the player when the player is translated or rotated. The easiest way to do this is to have the Interaction Manager be a child object of your player rig object, e.g., the **LMHeadMountedRig** object.

**Q: I have more questions that aren't answered here!**

A: Hop on over to the [developer forums][devforums] and we'll try to help you!

[devforums]: https://community.leapmotion.com/c/development