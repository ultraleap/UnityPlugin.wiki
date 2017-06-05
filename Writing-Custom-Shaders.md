The shaders that are included in the Graphic Renderer module are useful for a wide range of applications, but they will not cover _all_ of your use cases, and don't allow you to take advantage of custom channels, so at some point you might want to try your hand at writing some of your own custom shaders.  This page should give you all the information you need to make sure your shaders are compatible with the graphic renderer.

The header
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


