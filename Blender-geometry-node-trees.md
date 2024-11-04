Here you'll find an index of downloadable geometry node trees for use in Blender to generate shapes and meshes easily.

# Instructions

Click the download link, then click "download raw file" to save the .blend file to your device.

<img width="360" alt="firefox_EPch9NC3DT" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/b8af18a2-a683-4acb-89a3-618e539ca172">

1. In Blender, choose File > Append...
2. Navigate to the .blend file containing the geonode setup you wish to use and open it.
3. Within the .blend file, open the folder named "NodeTree".
4. Select the correct geometry nodetree, and then click "append".
5. You should now be able to use the nodetree in a GeometryNodes modifier.

## Protect the nodetree from deletion

Blender auto-purges any data-block (like a shader or nodetree) if there is no object using it when you close the application. This can be annoying if you wish to apply your geonode modifiers to all objects but keep the geonode preset in the file for future use. 

To prevent this from happening, next to the name of the nodetree in the node editor or the modifier pane, click the small shield icon. This will assign a "fake" user, meaning that Blender will not purge the nodetree when you quit Blender, even if nothing in your scene is using it.

<img width="360" alt="blender_JQSfakGrW3" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/74a5f185-747b-4c7e-8bf8-e13a8e6341f3">


# Pipe maker

<img width="640" alt="blender_g094w5eBxH" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/5c75e6cd-f3e6-426f-a64a-9d44b623aed2">

**Download**: [📄Kavs pipe maker.blend](../blob/main/Files/Kavs%20pipe%20maker.blend)

Create clean pipes with controllable curves. Perfect for engine parts!

* **Pipe radius**: Radius of the pipe.
* **Resolution**: Segment count for the sides of the pipe; e.g. 8 will give you an eight-sided (octagonal) pipe profile.
* **Curve segment count**: The number of segments a bend should have. Higher values look smoother but produce more geometry.
* **Max curve radius**: Radius of a bend in the pipe.
* **Use vertex groups**: Enable this to use a vertex weight group to control the radius of each bend.
* **Curve vertex group**: If **use vertex groups** is enabled, type the name of the vertex group here.
* **Fill caps**: When enabled, places an n-gon at the end of the generated pipes.
* **Shade smooth**: Whether the output should be shaded smooth or not.

## Tips
* If you're using a curve vertex group, the weight value of each value acts as a multiplier for the curve radius. For example, if your **max curve radius** is 5cm, vertices with a weight value of 0.5 will have a curve radius of 2.5cm.

## Bevel Weights Version

**Download**: [📄Kavs pipe maker bevel weights.blend](../blob/main/Files/Kavs%20pipe%20maker%20bevel%20weights.blend)

This version gives you more control over the individual bends but is a little slower to work with. 

Start by appending the node group to a mesh made by extruding a vertex as before. However this time place a bevel modifier set to ``Vertex`` mode and limit method to ``Weight`` and place the modifier **above ** the geometry node modifier.

![image](https://github.com/user-attachments/assets/1feb57bb-dce0-4f77-9fb1-a05d057bed83)

Select your mesh, and in vertex select mode within edit mode, chose individual vertices and give them a weight ``in Item>Vertex Data`` in the n panel. For the largest curve you want, give the vertex a weight of 1 and adjust the bevel amount in the bevel modifier. For tighter bends, simply give those vertices a lower bevel weight.

![image](https://github.com/user-attachments/assets/39648cb7-bc78-488e-b0ec-7bbf00fa7884)


# Strut maker

<img width="640" alt="blender_qmPhS6j3dG" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/44bfbc5f-efdd-433f-8679-5c13941c587d">

**Download**: [📄Kavs strut maker.blend](../blob/main/Files/Kavs%20strut%20maker.blend)

https://github.com/the-dev-hole/the_ksp_1_modding_bible/blob/main/Files/

Use this geonode setup to produce struts with tapered ends.

* **Strut radius**: Radius of the strut.
* **Resolution**: Segment count for the sides of the struts; e.g. 6 will give you a six-sided (hexagonal) strut profile.
* **Taper length**: The length of the taper portion from each end.
* **Taper amount**: How skinny the taper end should be. A value of 1 will be the same radius as your strut (no taper).

## Tips
* The geonode setup will result in a number of extra loop cuts. You can easily remove these loop cuts by adding a **Decimate** modifier set to the **Planar** mode below the strut maker geonodes modifier.

<img width="480" alt="Using Decimate modifier on strut" src="https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/8596816/b6ca3381-a0a3-4244-bbde-65a1c822db06">
