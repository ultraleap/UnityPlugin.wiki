# Getting Started with Unity Modules

## If you are starting a new project

Core is the only dependency for any Module. If you are installing any Unity Modules for a new project, you need only download the latest stable versions of Core and any modules of interest from [our developer page][devpage]. You can import new modules into your project at any time; to upgrade a module, simply delete its folder from your project to get rid of all of the files in that module, then import the latest module version. (However, if you are upgrading from a pre-4.1.7-Core module, see the section below).

## If you are upgrading

Module folder structure was changed significantly in Core 4.1.7, to make future updates much less of a hassle. However, this means that if you are upgrading from a project containing Core 4.1.6 or earlier, Interaction Engine 0.3.1 or earlier, Hands 2.1.1 or earlier, or any of the UI Input, Attachments, or Detection Examples modules, you will need to take special care during the upgrade process to delete all old files before importing any new module. Check out our [[instructions for upgrading | Upgrading-Unity-Modules]].

## Looking for the API docs?

Unity Modules are generally well-documented! If you're looking for more granular details on Core or any module, don't hesitate to dive into our [Doxygen-generated API documentation for the whole Unity Modules codebase]. **Coming Soon!**

## Which modules are right for you?

Choose a module to learn more about it.

- **[[Core 4.1.7 | Core-Assets]]**

  The dependency for all modules below, Leap Motion's Core Assets provide the foundation for VR applications with a minimal interface between Unity and the Leap Motion Controller and a collection of garbageless C# utilities. With Core, you can [[render a basic set of Leap hands | Core-Assets#renderhands]] or [[attach arbitrary objects to hand joints | Core-Assets#attachments]]. Even if you aren't using the Leap Motion Controller, you may enjoy our static Tween utility, Unity object utilities, or Query, our non-allocating LINQ implementation.

  - **[[Interaction Engine 1.0.0 | Interaction-Engine]]**

    Physics representations of hands and VR controllers fine-tuned with interaction heuristics to provide a fully-featured interaction API: grasping, throwing, stable 'soft' collision feedback, and proximity. The Interaction Engine comes with a suite of examples and prefabs to power **reliable, stable 3D user interfaces** as well as any physics-critical experiences akin to Leap Motion's [Blocks][] demo.

  - **[[Graphic Renderer 0.1.0 | Graphic-Renderer]]**

    Designed to address the needs of mobile rendering platforms and the ergonomics of personal VR/AR interfaces, the Graphic Renderer allows you to **render an entire curved, 3D, dynamic interface in 1-3 draw calls**. The Graphic Renderer can be used in tandem with the Interaction Engine; see [[ our integration page | combining-ie-and-gr]] on the subject, which includes an example project.

  - **[[Hands Module 2.1.1 | Hands-Module]]**
    
    The tools you need to rig your 3D hand assets to work with Leap hands, including the powerful [[auto-rigging tool | handsmodule#autorigging ]].

## Deprecated modules

These modules are currently compatible as of Core 4.1.7, but may become unsupported in the future.
  
  - _[[Interaction Engine 0.3.1 (compatibility release, deprecated) | Interaction-Engine-Beta]]_

    Support for this version of the Interaction Engine is limited. Only existing projects that contained earlier versions of the Interaction Engine beta version (pre-1.0.0) are recommended to upgrade to this module, which will preserve the project's script linkages. Upgrading from pre-1.0.0 versions of the Interaction Engine to 1.0.0 or later will break certain references in your project's scenes and require some work to restore functionality. **Warning:** This version of the Interaction Engine cannot co-exist with the latest version of the Interaction Engine in the same project.

  - _[[UI Input Module 1.2.0 (deprecated) | UI-Input-Module]]_

    The UI Input Module features a Leap Event System and a collection of prefabs that allow you to build UGUI (Canvas-based, flat) interfaces for your VR applications. This module's functionality is replaced largely by the Interaction Engine (3D physical interfaces) and the Graphic Renderer (easy curvature, mobile-friendly rendering).

  - _[[Attachments Module 1.0.4 (deprecated) | Attachments-Module]]_

    The latest version of Core (since 4.1.7) contains an AttachmentHands.cs script that reproduces the functionality of the Attachment Module hands with a more intuitive inspector interface.

  - _[[Detection Examples 1.0.3 (deprecated) | Detection-Examples-Module]]_

    Utility scripts in Core (since 4.1.7) largely reproduce the functionality contained in this module.

[devpage]: https://developer.leapmotion.com/unity/
[Blocks]: https://www.youtube.com/watch?v=oZ_53T2jBGg