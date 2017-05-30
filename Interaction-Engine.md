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

When you're ready to begin building your VR application with the Interaction Engine, these documents will be helpful:

- [[ Getting Started | Getting-Started-Interaction-Engine ]], a tutorial that will walk you through putting together a basic physics-sandbox and physical-UI application.
- [[ Scripting Interaction Objects | Scripting-Interaction-Objects ]], a basic primer for working with PhysX objects in Unity and examples for scripting common behaviors.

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