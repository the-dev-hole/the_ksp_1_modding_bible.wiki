A compendium of UV unwrapping techniques useful for creating clean, workable UV maps for texturing.

# Recommended Addons

Blender is by far the most popular 3D modelling software of choice for most KSP modders. However, its default UV manipulation tools can be a bit lackluster. It is highly recommended to use the following add-ons to which will make your UV unwrapping experience much more pleasant.

* TexTools https://github.com/franMarz/TexTools-Blender/releases
* UV Toolkit https://github.com/oRazeD/UVToolkit
* TexelDensityChecker (pay what you want, can be zero) https://mrven.gumroad.com/l/CEIOR

# Unwrapping cylinders

It’s recommended that for simple cylindrical objects, the UV map should be straightened to an equirectangular projection to make it easier to work with in a raster image editor. Unwrapping surfaces as rectangular islands also lets you pack each texture more efficiently, reducing texture resolution and saving on performance. Unfortunately, auto UV unwrap and even "smart" UV unwraps end up with strange mangled shapes that are tricky to work with.

Using Blender’s **cylinder project** works okay in a pinch in producing squared-off maps. Here a boattail is unwrapped, first by centering the cursor, then switching to an orthographic view before the operation is executed:

https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/50dfc38c-9f1e-485b-a338-4c94fd217a7d

However, it's still not ideal due to how it still stretches faces in the UV map, and still has trouble dealing with tapered shapes or surfaces at right angles.

A better way is to first UV unwrap with **project from view**, select an active face that’s fairly proportional and squared-off, and use **follow active quads**. The benefit of this approach is not only are faces more proportionally scaled, but it also works to “flatten out” other faces not normally mapped with the cylinder project mode. Here, a boattail is unwrapped, and the top and bottom faces are also included in the map when using this technique:

https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/24180634-66f2-4a00-bb4a-a01dd4da4d9e

* **Easier method with addons**: Some of the suggested addons mentioned at the top of the page such as UV toolkit or Textools have a 1 click UV rectify button. You can simply unwrap using the standard unwrap method after marking seams, select the UV island and click rectify. Do note that rectifying only works if the UV map consists entirely of quads. If you intend to say make lots of boolean cuts that could produce ngons, it may be advisable to unwrap and rectify the UV before applying the boolean modifiers.


https://github.com/user-attachments/assets/b00cde41-e40f-4f55-9f21-044cad2ddfaf



# Unwrapping rings

A similar technique to above can be used for circular arrangement of faces. Here, a mounting ring is projected from view; a face is then squared off, and with that face selected as active, **follow active quads** is used to convert the circular UV map into a very workable rectangular strip:

https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/a7043d33-c298-4dd3-b32a-bb0fa549d03e

# Unwrapping spheres

For spheres. Again, remember to centre the cursor to the centre of the sphere, and switch your viewport to an orthogonal view first before performing a **sphere project**:

https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/29605bdd-29d4-43d5-b5ab-ff6a71db886e