The shaders that are included in the Graphic Renderer module are useful for a wide range of applications, but they will not cover _all_ of your use cases, and don't allow you to take advantage of custom channels, so at some point you might want to try your hand at writing some of your own custom shaders.  This page should give you all the information you need to make sure your shaders are compatible with the graphic renderer.

The Header
----------

Inside of your CGPROGRAM/ENDCG tags, at the top of your code, you will need to define your variants, as well as import the correct cginc file.  When writing a shader, you *must* target a specific type of rendering method.  No shader can both support a baked renderer and a dynamic renderer, so make sure you know the difference and decide which rendering method you would like to target.  You can visit the [variants][] page to see which variants are used for which renderer, or take a look at the [BakedUnlit default shader][] or the [DynamicUnlit default shader][] for examples.  The general structure at the top of your shader will be:

    CGPROGRAM
    #pragma vertex vert
    #pragma fragment frag

    //definitions of your variants
    //include of either the bakedrenderer.cginc or the dynamicrenderer.cginc
    #include "UnityCG.cginc"

Custom channels
---------------

The next area is the area where you define your shader properties.  Things like _MainTex, _Color, or other uniform values.  This is the area where you also define your custom channels.  Custom channels allow you to pipe arbitrary per-graphic information into your shader for you to use as you please.  There are 4 types of custom channels on the Unity side (Float/Vector/Color/Matrix) but on the shader side there are only 3 types due to vectors and colors being of the same type.  You define them like so:

 - `DEFINE_FLOAT_CHANNEL(_ChannelName);` - Define a `float` channel with the name `_ChannelName`.
 - `DEFINE_FLOAT4_CHANNEL(_ChannelName);` - Define a `float4` channel with the name `_ChannelName`.
 - `DEFINE_FLOAT4x4_CHANNEL(_ChannelName);` - Define a `float4x4` channel with the name `_ChannelName`.

You can access custom channels from within the *vertex shader only* using the syntax:

    float perGraphicFloat = getChannel(_ChannelName);
    float4 perGraphicVector = getChannel(_ChannelName);
    float4x4 perGraphicMatrix = getChannel(_ChannelName);

The syntax is the same for all channel types, just make sure that the destination variable matches the channel type!

The vertex shader
-----------------

The vertex shader will look mostly the same, but will include a number of macros.

    v2f_graphic_baked vert (appdata_graphic_baked v) {
      BEGIN_V2F(v);

      v2f_graphic_baked o;
      APPLY_BAKED_GRAPHICS(v,o);

      return o;
    }


The notable elements of the vertex shader include:
 - `appdata_graphic_baked` - The input to the vertex shader must be a specific type compatible with the rendering method you are using.  If you are using the baked rendering method, that is `appdata_graphic_baked` and when using the dynamic renderer that is `appdata_graphic_dynamic`.  
 - `v2f_graphic_baked` - The output of the vertex shader must be a specific type compatible with the rendering method you are using.  If you are using the baked rendering method, that is `v2f_graphic_baked` and when using the dynamic renderer that is `v2f_graphic_dynamic`.  *However* if you want to output custom data you can define a struct of your own, just make sure to include the macro `V2F_GRAPHICAL` at the top, which will make sure all the required fields are included.
 - `BEGIN_V2F` - This macro must always be included at the top of your vertex shader.
 - `APPLY_BAKED_GRAPHICS` - This macro applies all of the transformations of your rendering method.  For the baked renderer the macro is `APPLY_BAKED_GRAPHICS` and for the dynamic renderer it is `APPLY_DYNAMIC_GRAPHICS`.  This macro takes in the appdata struct and fills the output struct with the correct data.

Anywhere inside of the vertex shader (but always *after* BEGIN_V2F) you can use the `getChannel` command to access custom channel data.  You are free to modify the input struct before the `APPLY_GRAPHICS` macro, or modify the output struct after the macro.  Since the macro is what applies the curved space (along with all other features) modifying vertex data before the macro will do the modifications in rectilinear space, and doing them after will do the modifications in curved space.

The Fragment Shader
-------------------

The fragment shader is business as usual!  There is nothing special you _need_ to do in the fragment shader in order to support graphic rendering.  The one thing you _can_ do is do an #ifdef using the `GRAPHICS_HAVE_COLOR` keyword.  If it is defined, the input to the fragment shader should have a color field, which is either taken from vertex colors, a runtime ting, or the multiplication of both!  You can use this keyword to better support colors when writing shaders that include variants.

Differences When Writing A Surface Shader
-----------------------------------------

There are only a few differences you need to be aware of when writing a surface shader.  You can also check out the default [Baked surface shader][] or [Dynamic surface shader][] for examples of how to write surface shaders that support the graphic renderer.

*Always* define both the `GRAPHIC_RENDERER_VERTEX_NORMALS` keyword and the `GRAPHIC_RENDERER_VERTEX_UV_0` keyword along with the definition for your variants.  They are always required for surface shaders.

*Always* define your custom Input struct with the `SURF_INPUT_GRAPHICAL` macro at the top, which will define all of the needed Input data to support the graphic renderer.

*Always* use the surface shader vertex:vert pattern to define a custom vertex shader.  Like the unlit vertex shader, the input must be either of type `appdata_graphic_baked` or `appdata_graphic_dynamic`.  Like the unlit shader, include the `BEGIN_V2F` macro at the top of your vertex shader (but after the `UNITY_INITIALIZE_OUTPUT` macro required in all surface shader vertex shaders).  

*Always* use the `APPLY_BAKED_GRAPHICS_STANDARD`/`APPLY_DYNAMIC_GRAPHICS_STANDARD` macros instead of the non-surface macros used in the unlit vertex shaders.  These macros take in the appdata struct, and your surface shader Input struct.

[variants]: https://github.com/leapmotion/UnityModules/wiki/Shader-Variants
[BakedUnlit default shader]: https://github.com/leapmotion/UnityModules/blob/develop/Assets/LeapMotion/Modules/GraphicRenderer/Shaders/BakedUnlit.shader
[DynamicUnlit default shader]: https://github.com/leapmotion/UnityModules/blob/develop/Assets/LeapMotion/Modules/GraphicRenderer/Shaders/DynamicUnlit.shader
[Baked surface shader]: https://github.com/leapmotion/UnityModules/blob/develop/Assets/LeapMotion/Modules/GraphicRenderer/Shaders/BakedSurface.shader
[Dynamic surface shader]: https://github.com/leapmotion/UnityModules/blob/develop/Assets/LeapMotion/Modules/GraphicRenderer/Shaders/DynamicSurface.shader