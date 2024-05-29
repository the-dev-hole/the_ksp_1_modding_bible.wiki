Here you'll find an index of downloadable shaders for use in Blender to procedurally generate visual effects for your parts.

# Instructions

Click the download link, then click "download raw file" to save the .blend file to your device.

<img width="360" alt="firefox_EPch9NC3DT" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/b8af18a2-a683-4acb-89a3-618e539ca172">

1. In Blender, choose File > Append...
2. Navigate to the .blend file containing the geonode setup you wish to use and open it.
3. Within the .blend file, open the folder named "Material".
4. Select the correct material, and then click "append".
5. You should now be able to select the material to use on your objects.

## Protect the nodetree from deletion

Blender auto-purges any data-block (like a shader or nodetree) if there is no object using it when you close the application. This can be annoying if you're only using these materials to bake textures with, but want keep the material preset in the file for future use. 

To prevent this from happening, next to the name of the material in the shader node editor or materials pane, click the small shield icon. This will assign a "fake" user, meaning that Blender will not purge the material when you quit Blender, even if nothing in your scene is using it.

<img width="360" alt="blender_okmDjCKYkW" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/7cb8891b-28a6-4633-8037-7c5a56f9a0d2">

# Edge wear shader

<img width="640" alt="blender_MeFWUJDVc0" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/7c630163-01aa-4839-b4d0-397e72fe2796">

**Download**: [📄Kavs edge wear shader.blend](../blob/main/Files/Kavs%20edge%wear%shader.blend)

Generate stockalike white edge wear markings across an entire part in a single click. Ignores smooth corners, but includes any sharp edges you manually designate.

## Bake instructions

* In the shader node tree, make sure you change the image node in the **Output** group to point to your destination file.

<img width="360" alt="blender_Xu30cLDD7t" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/fe6a89a1-a21c-4e6e-ab84-076b58d2e486">

* Bake using the **Cycles** rendering engine.
* Set the bake type to **Emit**.

<img width="360" alt="blender_AXhEWlcEa0" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/34354720-3d89-4f6c-b4a9-de7d28df63b9">

## Tips

* If your raster image editor supports masks, it's recommended to use these textures as a transparent map: Make a new layer filled with pure white, then simply copy the output of the edge wear texture map to the layer mask. The output will be the same white edge wear, but now transparent. Great for layer blending modes like Overlay.

<img width="360" alt="Photoshop_Lmzwc4JTND" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/6b20852e-6e34-42a6-870a-f7537225f033">


