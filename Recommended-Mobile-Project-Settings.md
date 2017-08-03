## Player Settings

### Resolution and Presentation

- Use 32-bit Display Buffer: **Disabled**
- Disable Depth and Stencil Buffer: **Enabled**

### Other Settings

- Multi-threaded Rendering: **Enabled**
- Static Batching: **Enabled**
- Dynamic Batching: **Enabled**

## Quality Settings

- Pixel Light Count: **1**
- Anti-Aliasing: **2x**
- Shadows: **Disabled Shadows**
- Blend Weights: **4 Bones**
  - Note: You may set Blend Weights to less than **4 Bones** as an optimization for your application, but if your scene uses [Rigged Hands][rigged-hands], you'll need to override the setting to use **4 Bones** for their skinned mesh renderer, otherwise they will render incorrectly.
- V Sync Count: **Every V Blank**

## Physics Settings

- Gravity: **-4.905**
- Enable PCM: **Enabled**

## Time Settings

- Fixed Timestep: **0.0111111**

[rigged-hands]: https://github.com/leapmotion/UnityModules/wiki/Core#rigged-hands