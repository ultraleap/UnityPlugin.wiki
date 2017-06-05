The shaders that are included in the Graphic Renderer module are useful for a wide range of applications, but they will not cover _all_ of your use cases, and don't allow you to take advantage of custom channels, so at some point you might want to try your hand at writing some of your own custom shaders.  This page should give you all the information you need to make sure your shaders are compatible with the graphic renderer.

Writing unlit shaders
---------------------

Unlit shaders are much more straightforward to write than surface shaders.  Inside of your CGPROGRAM/ENDCG tags, at the top of your code, you will need to define your variants, as well as import the correct cginc file.  When writing a shader, you *must* target a specific type of rendering method.  No shader can both support a baked renderer and a dynamic renderer, so make sure you know the difference and decide which rendering method you would like to target.  You can visit the [variants][] page to see which variants are used for which renderer, or take a look at the [BakedUnlit default shader][] or the [DynamicUnlit default shader][] for examples.  The general structure will be:

    CGPROGRAM
    #pragma vertex vert
    #pragma fragment frag

    #pragma shader_feature _ 
    #include "Assets/LeapMotion/Modules/GraphicRenderer/Resources/BakedRenderer.cginc"
    #include "UnityCG.cginc"
