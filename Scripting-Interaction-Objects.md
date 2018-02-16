# Working with PhysX objects in Unity

Before scripting behavior with the Interaction Engine, you should know the basics of working with PhysX Rigidbodies in Unity. Most importantly, you should understand Unity's physics scripting execution order:

1. FixedUpdate (user physics logic) **sometimes, but always with PhysX**
2. PhysX updates Rigidbodies and resolves collisions **sometimes, but always with FixedUpdate**
3. Update (user graphics logic) **once every frame**

Source: [this helpful chart from Unity][unity script callback order], via [the execution order page][execution order].

**FixedUpdate** happens just before the physics engine "PhysX" updates and is where user physics logic goes! This is where you should modify the positions, rotations, velocities, and angular velocities of your Rigidbodies to your liking before the physics engine *does physics to them*.

**FixedUpdate may happen 0 or more times per Update.** VR applications usually run at 90 frames per second to avoid sickening the user. Update runs once before the Camera in your scene renders what it sees to the screen or your VR headset. Unity's physics engine has a "fixed timestep" that is configured via Edit->Project Settings->Time. Here at Leap, we build applications with a fixed timestep of `0.0111111` to try and get a FixedUpdate to run once a frame, and this is the setting we recommend. But do note that FixedUpdate **is not** guaranteed to fire before every rendered frame, if your time-per-frame is less that your fixed timestep. Additionally, FixedUpdate may happen two or more times before a rendered frame: this will happen if you spend more than two fixed timesteps' worth of time on any one render frame (i.e. if you "drop a frame" because you tried to do too much work during one Update or FixedUpdate).

Naturally, because the Interaction Engine deals entirely in physics objects, **all interaction object callbacks occur during FixedUpdate**. While we're on the subject of potential gotchas, here are a few more gotchas when working with physics:

- The update order (FixedUpdate, PhysX, Update) implies that if you move physics objects via their Rigidbodies during Update and not during FixedUpdate, the new positions/rotations will not be visible until the *next* update cycle, after the physics engine manipulates objects' Transforms via their Rigidbodies.
- When you move a PhysX object (Rigidbody) via its Transform (`transform.position` or `transform.rotation`) _instead of its Rigidbody_ (`rigidbody.position` or `rigidbody.rotation`), you **force PhysX to immediately do some heavy recalculations internally**, so if you do this a lot to a bunch of physics objects a frame, it could be bad news for your framerate. Generally, we don't recommend doing this! (But sometimes it's necessary.)

# Custom layers for interaction objects

Have a custom object layer setup? No problem. Interaction objects need to switch between two layers at runtime: One to exist on when the object **can** collide with your hands (think "contact enabled"), and one to exist on when the object **can't** collide with your hands (When "contact disabled", and also when **grasping** the object).

On a specific Interaction Behaviour under its **Layer Overrides** header, check `Override Interaction Layer` and `Override No Contact Layer` in its inspector to specify custom layers to use for the object when contact is enabled or disabled (e.g. due to being grasped). These layers must follow collision rules with respect to the **contact bone layer**, which is the layer that contains the Colliders that make up the bones in Interaction Hands or Interaction Controllers. (The contact bone layer is usually automatically generated, but you can specify a custom layer to use for Interaction Controllers in the Interaction Manager's inspector.) The rules are as follows:

- The Interaction Layer should have collision enabled with the contact bone layer.
- The No Contact layer should **NOT** have collision enabled with the contact bone layer.
- (Any collision configuration is allowed for these layers with respect to any non-contact-bone layers.)

You can override both or only one of the layers for interaction objects as long as these rules are followed.

# Writing custom behaviors for interaction objects

Be sure to take a look at examples 2 through 6 to see how interaction objects can have their behavior fine-tuned to meet the specific needs of your application. The standard workflow for writing custom scripts for interaction objects goes something like this:

- Be sure your object has an [[ InteractionBehaviour | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_behaviour.html ]] component (or an [[ InteractionButton | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_button.html ]] or [[ InteractionSlider | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_slider.html ]] component, each of which inherit from InteractionBehaviour).
- Add your custom script to the interaction object and initialize a reference to the InteractionBehaviour component.
```csharp
using Leap.Unity.Interaction;
using UnityEngine;

[RequireComponent(typeof(InteractionBehaviour))]
public class CustomInteractionScript : MonoBehaviour {

  private InteractionBehaviour _intObj;

  void Start() {
    _intObj = GetComponent<InteractionBehaviour>();
  }

}
```
- Check out the API documentation (or take advantage of IntelliSense!) for the [[ InteractionBehaviour | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_behaviour.html  ]] class to get a sense of what behavior you can control through scripting, or look at the examples below.

# Examples for defining custom interaction behaviors

## Disabling/enabling interaction types at runtime

Disabling and enabling **hover**, **contact**, or **grasping** at or before runtime is a first-class feature of the Interaction Engine. You have two ways to do this:

### Option 1: Using controller interaction types

The [[ InteractionController | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_controller.html ]] class provides the `enableHovering`, `enableContact`, and `enableGrasping` properties. Setting any of these properties to false will immediately fire "End" events for the corresponding interaction type and prevent the corresponding interactions from occurring **from this controller towards any interaction object**.

### Option 2: Using object interaction overrides

The [[ InteractionBehaviour | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_behaviour.html ]] class provides the `ignoreHover`, `ignoreContact`, and `ignoreGrasping` properties. Setting any of these properties to true will immediately fire "End" events for the corresponding interaction type (for this object only) and prevent the corresponding interactions from occurring **from any controller towards this interaction object**.

## Constraining an object's held position and rotation

### Option 1: Use PhysX constraints

The Interaction Engine will obey the constraints you impose on interaction objects whose Rigidbodies you constrain using [Joint][joint] components. If you grasp a *non-kinematic* interaction object that has a Joint attached to it, the object will obey the constraints imposed by that joint.

**If you add or remove an interaction object's Joints at runtime** and your object is graspable, you should call `_intObj.RefreshPositionLockedState()` to have the object check whether any attached Joints or Rigidbody state lock the object's position. Under these circumstances, the object must choose a different grasp orientation solver to give intuitively correct behavior. Check [[ the API documentation on this method | https://developer.leapmotion.com/documentation/unity/class_leap_1_1_unity_1_1_interaction_1_1_interaction_behaviour.html#a33f9f48f2c6375cb926cc94ea2cb6f24 ]] for more details.

### Option 2: Use the OnGraspedMovement callback

When grasped, objects fire their OnGraspedMovement callback **right after the Interaction Engine moves them with the grasping controller**. That means you can take advantage of this callback to **modify the Rigidbody position and/or rotation** just before PhysX performs its physics update. Setting up this callback will look something like this:

```csharp

private InteractionBehaviour _intObj;

void Start() {
  _intObj = GetComponent<InteractionBehaviour>();
  _intObj.OnGraspedMovement += onGraspedMovement;
}

private void onGraspedMovement(Vector3 presolvedPos, Quaternion presolvedRot,
                               Vector3 solvedPos,    Quaternion solvedRot,
                               List<InteractionController> graspingControllers) {
  // Project the vector of the motion of the object due to grasping along the world X axis.
  Vector3 movementDueToGrasp = solvedPos - presolvedPos;
  float xAxisMovement = movementDueToGrasp.x;

  // Move the object back to its position before the grasp solve this frame,
  // then add just its movement along the world X axis.
  _intObj.rigidbody.position = presolvedPos;
  _intObj.rigidbody.position += Vector3.right * xAxisMovement;
}

```

## Constraining an interaction object's position and rotation generally

The principles explained above for constraining a **held** interaction object's position and rotation also apply to constraining the interaction object's position and rotation even when it is not held. Of course, Rigidbody Joints will work as expected.

When scripting a custom constraint, however, instead of using the OnGraspedMovement callback, the Interaction Manager provides an OnPostPhysicalUpdate event that fires just after its FixedUpdate, in which it updates interaction controllers and interaction objects. This is would be a good place to apply your physical constraints.

```csharp

private InteractionBehaviour _intObj;

void Start() {
  _intObj = GetComponent<InteractionBehaviour>();
  _intObj.manager.OnPostPhysicalUpdate += applyXAxisWallConstraint;
}

private void applyXAxisWallConstraint() {
  // This constraint forces the interaction object to have a positive X coordinate.
  Vector3 objPos = _intObj.rigidbody.position;
  if (objPos.x < 0F) {
    objPos.x = 0F;
    _intObj.rigidbody.position = objPos;

    // Zero out any negative-X velocity when the constraint is applied.
    Vector3 objVel = _intObj.rigidbody.velocity;
    if (objVel.x < 0F) {
      objVel = 0F;
      _intObj.rigidbody.velocity = objVel;
    }
  }
}

```

## Applying forces to an interaction object

If your interaction object is not actively being touched by an Interaction Hand or an Interaction VR Controller, you may apply forces to your Rigidbody using the standard API provided by Unity. However, when an object experiences external forces that press it into the user's controller or the user's hand, **the "soft contact" system provided by the Interaction Engine requires special knowledge of those external forces to properly account for them**. In any gameplay-critical circumstances involving forces of this nature, you should use the Forces API provided by interaction objects:

```
_intObj.AddLinearAcceleration(myAccelerationAmount)
_intObj.AddAngularAcceleration(myAngularAccelerationAmount)
```

These accelerations are ultimately applied using the Rigidbody forces API, but are also noted by the "soft contact" system, to prevent the object from nudging its way _through_ any interaction controllers due to repeated application of these forces.

[unity script callback order]: https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg
[execution order]: https://docs.unity3d.com/Manual/ExecutionOrder.html
[rigidbody]: https://docs.unity3d.com/ScriptReference/Rigidbody.html
[collider]: https://docs.unity3d.com/ScriptReference/Collider.html
[joint]: https://docs.unity3d.com/Manual/Joints.html