**page under construction**

The Interaction Engine allows users to work with your VR application by interacting with *physical* or *pseudo-physical* objects. Whether a baseball, a [block][blocks], a virtual trackball, a button on an interface panel, or a hologram with more complex affordances, if there are objects in your application you need your user to be able to **hover near**, **touch**, or **grasp** in some way, the Interaction Engine can do some or all of that work for you.

## Getting your hands dirty

You can find latest stable Interaction Engine package [on our developer site][devsite].

If you take a look at the examples that come with the package, you'll notice some common patterns that are good to follow when building things with the Interaction Engine.

### The basic Components of interaction

- [[ Interaction Behaviour | TODO-Link-To-API ]]: Requires a Rigidbody and a Collider. This is an object the user can interact with. You'll see this referred to as an "interaction object". It just means a GameObject with an InteractionBehaviour attached to it.
- [[ Interaction Manager | TODO-Link-To-API ]]: This object receives FixedUpdate from Unity and then handles all the internal logic that makes interactions possible, including updating hand/controller data and interaction object data. **You need one of these in your scene for interaction objects to function.** A good place for it is right underneath your player's top-level camera rig object (the object you would move if you were to translate your player character).
- [[ Interaction Controller | TODO-Link-To-API ]]: Interaction controllers are anything that interacts with interaction objects, whether by picking them up, touching them, hitting them, or just being near them. Technically speaking, this is an abstract type that can either actually be the [[ user's hand via the Interaction Hand component | TODO-Link-To-API ]] or a [[ VR Controller via the Interaction VR Controller component | TODO-Link-To-API ]], **each of which should sit beneath the Interaction Manager in the hierarchy.**

### Physical by default

When you add an InteractionBehaviour component to an object, a couple of things happen automatically:

- If it didn't have one before, the object will gain a [Rigidbody][rigidbody] component with gravity enabled, making it a physically-simulated object governed by Unity's PhysX engine. If your object doesn't have a [Collider][collider], it will fall through the floor!
- Assuming you have an Interaction Manager with one or more interaction controllers beneath it, you'll be able to pick up, poke, and smack the object with your hands or VR controller.

The first example in the Interaction Engine package showcases the default behavior of a handful of different objects when they first become interaction objects.

### Working with PhysX objects in Unity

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

### Writing custom behaviors for interaction objects

Be sure to take a look at examples 2 through 6 to see how interaction objects can have their behavior fine-tuned to meet the specific needs of your application. The standard workflow for writing custom scripts for interaction objects goes something like this:

- Be sure your object has an [[ InteractionBehaviour | TODO-Link-To-API ]] component (or an [[ InteractionButton | TODO-Link-To-API ]] or [[ InteractionSlider | TODO-Link-To-API ]] component, each of which inherit from InteractionBehaviour).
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
- Check out the API documentation (or take advantage of IntelliSense!) for the [[ InteractionBehaviour | TODO-Link-To-API  ]] class to get a sense of what behavior you can control through scripting, or look at the examples below.

## Examples for defining custom interaction behaviors

### Disabling/enabling interaction types at runtime

Disabling and enabling **hover**, **contact**, or **grasping** at or before runtime is a first-class feature of the Interaction Engine. You have two ways to do this:

#### Option 1: Using controller interaction types

The [[ InteractionController | TODO-Link-To-API ]] class provides the `enableHovering`, `enableContact`, and `enableGrasping` properties. Setting any of these properties to false will immediately fire "End" events for the corresponding interaction type and prevent the corresponding interactions from occurring **from this controller towards any interaction object**.

#### Option 2: Using object interaction overrides

The [[ InteractionBehaviour | TODO-Link-To-API ]] class provides the `ignoreHover`, `ignoreContact`, and `ignoreGrasping` properties. Setting any of these properties to true will immediately fire "End" events for the corresponding interaction type (for this object only) and prevent the corresponding interactions from occurring **from any controller towards this interaction object**.

### Constraining an object's held position and rotation

#### Option 1: Use PhysX constraints

The Interaction Engine will obey the constraints you impose on interaction objects whose Rigidbodies you constrain using [Joint][joint] components. If you grasp a *non-kinematic* interaction object that has a Joint attached to it, the object will obey the constraints imposed by that joint.

**If you add or remove an interaction object's Joints at runtime** and your object is graspable, you should call `_intObj.RefreshPositionLockedState()` to have the object check whether any attached Joints or Rigidbody state lock the object's position. Under these circumstances, the object must choose a different grasp orientation solver to give intuitively correct behavior. Check [[ the API documentation on this method | TODO-Link-To-API ]] for more details.

#### Option 2: Use the OnGraspedMovement callback

When grasped, objects fire their OnGraspedMovement callback **right after the Interaction Engine moves them with the grasping controller**. That means you can take advantage of this callback to **modify the Rigidbody position and/or rotation** just before PhysX performs its physics update. Setting up this callback will look something like this:

```csharp

private InteractionBehaviour _intObj;

void Start() {
  _intObj = GetComponent<InteractionBehaviour>();
  _intObj.OnGraspedMovement += onGraspedMovement;
}

private void onGraspedMovement(Vector3 presolvedPos, Quaternion presolvedRot,
                               Vector3 solvedPos,    Quaternion solvedRot,
                               InteractionController graspingController) {
  // Project the vector of the motion of the object due to grasping along the world X axis.
  Vector3 movementDueToGrasp = solvedPos - presolvedPos;
  float xAxisMovement = movementDueToGrasp.x;

  // Move the object back to its position before the grasp solve this frame,
  // then add just its movement along the world X axis.
  _intObj.rigidbody.position = presolvedPos;
  _intObj.rigidbody.position += Vector3.right * xAxisMovement;
}

```

### Constraining an interaction object's position and rotation generally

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

### Applying forces to an interaction object

If your interaction object is not actively being touched by an Interaction Hand or an Interaction VR Controller, you may apply forces to your Rigidbody using the standard API provided by Unity. However, when an object experiences external forces that press it into the user's controller or the user's hand, **the "soft contact" system provided by the Interaction Engine requires special knowledge of those external forces to properly account for them**. In any gameplay-critical circumstances involving forces of this nature, you should use the Forces API provided by interaction objects:

```
_intObj.AddLinearAcceleration(myAccelerationAmount)
_intObj.AddAngularAcceleration(myAngularAccelerationAmount)
```

These accelerations are ultimately applied using the Rigidbody forces API, but are also noted by the "soft contact" system, to prevent the object from nudging its way _through_ any interaction controllers due to repeated application of these forces.

# Scrap Area (delete me)

The Interaction Engine solves a few important problems that arise when building interactive experiences with hands:

- **How should "physical" objects behave when a user's hand collides with them?**
    - The [InteractionBehaviour][intbehaviour] component, by default, will make physical objects in Unity (think [Rigidbody](https://docs.unity3d.com/ScriptReference/Rigidbody.html) + [Collider](https://docs.unity3d.com/ScriptReference/Collider.html)) behave in a physically intuitive way. The user will be able to poke, flick, grasp, pick up, and throw objects with a reasonable guarantee that the objects will not behave in a strange way.

- **How can I tell when a user is trying to grasp an object?**
    - Many controller solutions for VR use dedicated grasping buttons to allow users to pick up and throw virtual objects. Hands, unfortunately, don't have buttons. Thankfully, the Interaction Engine provides a grasping classifier that analyzes the fingertips and the colliders on rigidbodies to produce grasp events. These events are hooked into the [InteractionBehaviour][intbehaviour] component, which provides an easy-to-use grasping API.

- **How can I build compelling virtual interfaces with Leap Motion?**
    - **TODO: ADDME -- link to UI example**


## Getting Started

The Interaction Engine provides two fundamental MonoBehaviour components that enable intuitive physical interaction design with Leap Motion: InteractionManager, and InteractionBehaviour. To use the Interaction Engine, your scene needs simply needs an Interaction Manager, and some Interaction Behaviours.

- [**InteractionManager**][intmanager]
    - The Interaction Manager keeps track of [InteractionBehaviours][intbehaviour] in your Unity scene, spawns [InteractionHands][inthand] for the player's tracked Leap hands, and provides interaction callbacks in a [very specific order][intcallbacks]. Simply create a GameObject and add an InteractionManager component to it, and, optionally modify its exposed settings.
- [**InteractionBehaviour**][intbehaviour]
    - The Interaction Behaviour provides the per-object API for building physical interactions. This component goes on any object that you'd like the user to be able to interact with; it will also need a Rigidbody and a Collider. Once added, the InteractionBehaviour can provide [hover][inthover] information and callbacks for nearby hands, [contact][intcontact] information and callbacks for hands that may be touching the object, and a [grasping][intgrasping] API for performing actions or manipulating the object while it is held.


[intmanager]: (FIXME) "Interaction Manager"
[intbehaviour]: (FIXME) "Interaction Behaviour"
[inthand]: (FIXME) "Interaction Hand"
[intcallbacks]: (FIXME) "Interaction callbacks"
[inthover]: (FIXME) "Interaction Behaviour: Hovering"
[intcontact]: (FIXME) "Interaction Behaviour: Contact"
[intgrasping]: (FIXME) "Interaction Behaviour: Grasping"

##### To import the Interaction Engine into a Unity project

- Download the latest Core package and Interaction Engine package from [our developer site][devsite].
- Start a Unity project in Unity 5.5 or later.
- Import the Core package into your Unity project. (Double-click on the .unitypackage while your project is open, or go to Assets->Import Package...)
- Import the Interaction Engine package into your Unity project.

##### To see a simple example of the Interaction Engine in action

- Go to `LeapMotion/Modules/InteractionEngine/Examples/` and open one of the example scenes.

##### To build a basic project with the Interaction Engine

- Drag the LeapCameraRig prefab into your scene from `LeapMotion/Core/Prefabs/`.
- **MORE STUFF TO COME**

[devsite]: https://developer.leapmotion.com/unity "Leap Motion Unity Developer site"
[blocks]: https://www.youtube.com/watch?v=oZ_53T2jBGg&t=1m11s "Leap Motion Blocks demo"
[rigidbody]: https://docs.unity3d.com/ScriptReference/Rigidbody.html
[collider]: https://docs.unity3d.com/ScriptReference/Collider.html
[joint]: https://docs.unity3d.com/Manual/Joints.html
[unity script callback order]: https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg
[execution order]: https://docs.unity3d.com/Manual/ExecutionOrder.html