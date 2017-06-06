** Pardon our dust! This page under construction. **

# Hovering

In total, hover functionality in the Interaction Engine consists of two features, referred to as 'Hover' and 'Primary Hover' respectively.

## Proximity feedback ("Hover")

Any interaction object within the Hover Activity Radius around an Interaction Controller's hover point will receive the OnHoverBegin, OnHoverStay, and OnHoverEnd callbacks and have its `isHovered` state set to true, as long as both the hovering controller and the interaction object have their hover settings enabled. Interaction objects provide a public getter for getting the closest hovering interaction controller as well. In general, hover information is useful when scripting visual and audio feedback related to proximity.

## Primary Hover

Interaction controllers define one or more "primary hover points," and the closest interaction object (that is currently hovered by an interaction controller) to any of the interaction controller's primary hover points will become the primarily hovered object of that controller. This status that can be queried at any time using a controller's `primaryHoveredObject` property or an interaction object's `isPrimaryHovered` property.

Fundamentally, primary hover is the feature that turns unreliable interfaces into reliable ones when _only the primary hovered object_ of a given interaction controller can be depressed or otherwise interacted-with by that controller. This is why the button panel in [[Example 2 (Basic UI) | Getting-Started-%28Interaction-Engine%29#example-2-basic-ui-in-the-interaction-engine]] will only depress one button per hand at any given time, even if you clumsily throw your whole hand into the panel. The InteractionButton, InteractionToggle, and InteractionSlider classes all implement this primary-hover-only strategy in order to produce more reliable interfaces.

# Contact

Contact in the Interaction Engine consists of two subsystems:
- **Contact Bones**, which are Rigidbodies with a single Collider and a ContactBone component that holds additional contact data for hands and controllers, and
- **Soft Contact**, which activates when Contact Bones get too dislocated from their target positions and rotations -- in other words, when a hand or interaction controller jams itself too far "inside" an interaction object.

## Contact Bones

Interaction controller implementations are responsible for constructing and updating a set of GameObjects with Rigidbodies, Colliders, and ContactBone components, referred to as contact bones. The controller also is responsible for defining the "ideal" position and rotation for a given contact bone at all times. During the FixedUpdate, an interaction controller will set each of its contact bones' velocities and angular velocities such that the contact bone will reach its ideal position and rotation by the _next_ FixedUpdate. These velocities then propagate through the Unity's physics engine (PhysX) update and may the bones may collide against objects in the scene, which will apply forces to them.

Additionally, at the beginning of every FixedUpdate, an interaction controller checks how dislocated a contact bone is from its intended position and rotation. If this dislocation becomes too large, the interaction controller will switch into Soft Contact mode, which effectively disables its contact bones by converting them into [Trigger][triggers] colliders.

## Soft Contact

Soft Contact is essentially an alternative to the standard physical paradigm in physics engines of treating Rigidbodies as, well, perfectly rigid bodies. Instead, relative positions, rotations, velocities, and angular velocities are calculated as the trigger colliders of contact bones pass through the colliders of interaction objects, and custom velocities and angular velocities are applied each frame to any interaction objects that are colliding with the bones of an interaction controller in soft contact mode so that the controller and object will resist motions _deeper into_ the object but freely allow motions _out of_ the object.

If debug drawing is enabled on your Interaction Manager, you can tell when an interaction controller is in Soft Contact mode because its contact bones (by default) will render as white instead of green.

# Grasping

When working with VR controllers, grasping is a pretty basic feature to implement: simply define which button should be used to grab objects, and use the motion of the grasp point to move any grasped object. However, when working with Leap hands, we no longer have the simplicity of dealing in digital buttons. Instead, we've implemented a finely-tuned heuristic for detecting when a user has intended to grasp an interaction object. Whether you're working with VR controllers or hands, the grasping API in the Interaction Engine provides a common interface for constructing logic around grasping, releasing, and throwing.

## Grasped pose & object movement

When an interaction controller picks up an object, the default implementation of all interaction controllers assumes that the intended behavior is for the object to follow the grasp point. Grasp points are explicit for InteractionVRControllers and are implicit for Interaction Hands, but the resulting behavior is the same in either case.

Objects are moved when held under one of two mutually exclusive movement modes: Kinematic, or Nonkinematic. By default, kinematic interaction objects will move kinematically when grasped, and nonkinematic interaction objects will move nonkinematically when grasped. When moving kinematically, an interaction object's rigidbody position and rotation _are set explicitly_, effectively teleporting the object to the new position and rotation. This allows the grasped object to clip through colliders it otherwise would not be able to penetrate. Nonkinematic grasping motions, however, cause an interaction object to instead _receive a velocity and angular velocity_ that will move it to its new target position and rotation on the next physics engine update, which allows the object to collide against objects in the scene before reaching its target grasped position.

When an object is moved because it is being held by a moving controller, a [[special callback | Scripting-Interaction-Objects#option-2-use-the-ongraspedmovement-callback]] is fired right after the object is moved, which you should subscribe to if you wish to modify how the object moves while it is grasped. Alternatively, you can disable the `moveObjectWhenGrasped` setting on interaction objects to prevent their grasped motion entirely (which will no longer cause the callback to fire).

## Throwing

When a grasped object is released, its velocity and angular velocity are controlled by an object whose class implements the IThrowHandler interface. IThrowHandlers receive updates every frame during a grab so that they can accumulate velocity and angular velocity data about the object -- most often, only the latest few frames of data are necessary. When the object is finally released, they get an OnThrow call, which in the default implementation (SlidingWindowThrow) sets the velocity of the object based on a recent historical average of the object's velocity while grasped. In practice, this results in greater intentionality in a user's throws.

However, if you'd like to create a different implementation of a throw, you can implement a new IThrowHandler and set the public `throwHandler` on any interaction object to change how throws behave.

[triggers]: https://docs.unity3d.com/ScriptReference/Collider-isTrigger.html