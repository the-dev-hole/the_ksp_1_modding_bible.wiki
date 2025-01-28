The MLI Generator was created to improve the visual appearance and quality of KSP parts with multi-layer insulation (MLI). Past efforts had to either be done by hand, which was slow and rarely satisfying to the part authors, or through cloth simulations, which were highly realistic but computationally expensive and often difficult to control. The MLI Generator attempts to use procedural noise generation in Blender's shader tree to offer an alternative that is easy to use, highly configurable, and scalable. The MLI Generator is also intended to improve the workflow for Resurfaced PBR conversion on large part mods like Restock.

The general workflow is to apply the shader onto the part(s) in question, configure fold characteristics, add custom crumpleness and fold vector maps if desired, and then bake and export the result to a normal or bump map. The normal/bump map can then be combined with the rest of the part textures by the author as desired.

# Overview

The MLI Generator has the following features:

* Automatic generation of MLI-like folds and crumples using a combination of Gabor, Voronoi, and fBM noise
* Leverages edge detection and directional vectors to create realistic "wrapped" appearances
* Out-of-the-box improvements when used existing Restock/alike geometry
* Configurable parameters to adjust fold characteristics like evenness, intensity, size, etc.
* Intensity and fold direction control through optional, custom maps that are easy to author for extra control
* Output to either tangent-space normal map or greyscale bump/heightmap

Note that the MLI Generator _only_ produces a bump/normal map

## Quick Start Guide

1. Start with a Blender file containing the part model(s). The models should be UV unwrapped as desired for the final product.
2. Import the MLI Generator material: File > Append..., and browse for the procedural MLI .blend file. Append the **material** called "MLI 2.0".
3. Set the target part's material to MLI 2.0.
4. In the shader editor window, adjust the properties of the MLI 2.0 node and the Fold & Crumple Map Configurator to taste. Setting the viewport shading mode to "rendered" is recommended to preview results.
5. If desired, add a custom fold vector map and/or crumple map, and input the image into the corresponding inputs of the Map Configurator node.
6. In the "export image" frame, select or create a new blank output texture. The resulting normal/bump map will be baked to this image.
7. When you're ready to bake, select the export image node (not the frame) in the shader editor. If you want to create a normal map, simply set the bake type to Normal and click bake. For a greyscale bump map, connect the Heightmap output directly into the Material Output node's Surface input, then set the bake type to Normal, then click bake.
8. After some time, the baked result can be viewed in the image editor. Click Image > Save As to save the image to your drive. The baked image can now be brought into an image editor of your choice to be masked out and combined with the rest of your part textures.


# Custom crumple and fold vector map

This section covers the creation of a custom crumple and vector map that can be used to give fine control over the location and appearance of extra folds and wrinkles where the automatic geometry edge detection is insufficient. For example, you may wish to imply a depression or bump in the surface that otherwise does not exist in its real geometry.

## Fold vector map

The fold vector map is a type of normal map that allows the part author to adjust the direction of folds in certain places on the texture. The custom fold vector map is combined on top of an automatically generated, edge-detection-based fold vector map to produce the final result.

* The fold vector map is similar to a tangent-space normal map. Ignoring the blue channel, the red channel determines the X (horizontal) component, and the green channel determines the Y component.
* The simplest way to create a custom fold vector map is to create a heightmap of all the extra bumps and depressions, then use a conversion tool like NormalMapOnline to generate a normal map. For best results, however, it is recommended to blur the resultant normal map, as sharp, well-defined shapes will translate to unnatural "creases" in the generated MLI texture.

## Crumple map

The crumple map is a greyscale map that allows the part author to manually increase or decrease crumple intensity in certain places on the texture. The custom crumple map is combined with the edge-detection-based generated crumple map.

* The custom crumple map uses 50% grey as a baseline, meaning no change to the generated crumple map.
* Areas lighter than 50% grey (up to pure white) will increase crumpleness in that area on top of the generated crumple map.
* Areas darker than 50% grey (down to pure black) will decrease crumpleness in that area.

The generated crumple map can also be overridden completely by reducing the "Generated Crumple Strength" parameter of the Map Configurator node to 0.