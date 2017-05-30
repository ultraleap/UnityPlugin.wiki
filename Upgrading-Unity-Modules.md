## General instructions for upgrading to new module versions

If your project only contains modules from June 1st, 2017 or onwards, the modules in your project can all be found under the following file structure:

- Core: `Assets/LeapMotion/Core`
- Modules: `Assets/LeapMotion/<module-name>`

To upgrade a module, simply delete the relevant folder in `LeapMotion` and import the latest module package. With rare exception for updates containing significant and breaking changes, your scene files should regain any linkages with Leap Motion assets after you import the latest module.

Note that if you are upgrading Core, it is recommended that you also ensure your modules are up-to-date, especially if you encounter build errors after the upgrade.

## Special upgrade instructions (projects containing modules older than June 1st, 2016)

If your project contains modules released prior to June 1st, 2016, you'll have a one-time special upgrade path to follow to get up-to-date.

Leap Motion's Unity Modules prior to June 1st placed its files in the following locations in your Assets folder:

- Core: `Assets/LeapMotion` and `Assets/Plugins`
- Modules: `Assets/LeapMotionModules`

To upgrade to the latest version of Core and the latest Modules:

1. Delete the Core module's scripts.
  - Delete `Assets/LeapMotion`.
2. Delete other modules' scripts.
  - Delete `Assets/LeapMotionModules`
3. Delete Leap plugins from their old locations.
  - Delete `Assets/Plugins/LeapCSharp.NET3.5.dll`
  - Delete `Assets/Plugins/libLeapC.so`
  - Delete `Assets/Plugins/x86/LeapC.dll`
  - Delete `Assets/Plugins/x86_64/LeapC.dll`
  - Delete `donotdelete.txt`. Who put that there, anyway?

With these steps completed, you're ready to import the latest version of Core and any desired modules into your project.