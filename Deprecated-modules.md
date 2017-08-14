These modules are **still compatible** as of Core 4.3.0, but may become unsupported in the future.
  
- _[Interaction Engine 0.3.1 (compatibility release, deprecated)][ie-beta]_

  **Warning:** This version of the Interaction Engine is incompatible with the latest version of the Interaction Engine in the same project. Support for this version of the Interaction Engine is limited. Only existing projects that contained earlier versions of the Interaction Engine beta version (pre-1.0.0) are recommended to upgrade to this module, which will preserve the project's script linkages. Upgrading from pre-1.0.0 versions of the Interaction Engine to 1.0.0 or later will break certain references in your project's scenes and require some work to restore functionality. If you're upgrading to 1.0.0 from this version, be sure to delete all files from this version first.

- _[UI Input Module 1.2.1 (deprecated)][ui-input]_

  The UI Input Module features a Leap Event System and a collection of prefabs that allow you to build UGUI (Canvas-based, flat) interfaces for your VR applications. This module's functionality is replaced largely by the Interaction Engine (3D physical interfaces) and the Graphic Renderer (easy curvature, mobile-friendly rendering).

- _[Attachments Module 1.0.5 (deprecated)][attachments-module]_

  The latest version of Core (since 4.2.0) contains an AttachmentHands.cs script that reproduces the functionality of the Attachment Module hands with a customized inspector interface. Attachment Hands as a concept has migrated to Core to satisfy dependencies for other Modules and examples.

- _[Detection Examples 1.0.4 (deprecated)][detection-utilities]_

  The examples in this module demonstrate scripts in Core that have been deprecated and removed in a future Core release, since most of their functionalities have been superseded by more recent Modules or Core features.