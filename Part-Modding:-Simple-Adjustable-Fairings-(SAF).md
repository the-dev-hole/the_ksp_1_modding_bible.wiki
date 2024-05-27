Guide written by Zorg.

SAF supports 4 different types of gameobjects (plus you will need a model for the actual base itself). The fairing can be a separate mu from the fairing base itself. This is useful if you want to add SAFs to a pre-existing fairing base Mu or if you want to use the base mu for stock or PF fairings as well.
Making the root of the fairing base exactly where the fairing begins if possible can greatly simply final config setup although this is not strictly necessary.
NOTE: Before starting to cut your mesh vertically it is suggested to save a version of it to use as your source to fix normals. See section on Fixing Normals for information
## Types of fairing Elements
Cone is mandatory, this is pretty self explanatory. there needs to be one of these. It is always present.

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/1790d952-1e73-4996-aa8e-1eaef1a32b7c)

Wall is optional. but a wall is needed for a fairing to be adjustable. It is not visible until the player increases the no of segments in the VAB part action window from 0 to 1 or more. The max number of segments can be limited as desired (see config setup later in this guide).

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/e8bf74d6-1f9c-459d-9dfa-8f4c2b24fc76)

Wallbase is also optional. Wallbase is like a wall but is always present and will only have one of them. So the minimum size for a fairing with a wallbase will be Wallbase+Cone. When you add segments, the Wall segments will be inserted between the Wallbase and the Cone. This is used if you want a unique lower segment for your fairing such as on this Titan 3E one.

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/98dd3c8c-af7e-473d-aa99-69348c0c73f5)

The cap is again optional. its used when you have slightly asymmetric designs. It is attached only to the first out of however many cone slices there are.

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/44d026a9-50e6-4df8-9781-16f5fd0656d3)

The fairings support an arbitrary number of slices. So you can have a 2 slice fairing that splits into halves or a trisector that splits into 3 or more. So you just design your mesh accordingly.

The fairings do need colliders. I use box colliders for most of it (since KSP doesnt do concave colliders) with a mesh for tip of the cone or just seal off the top with a copy of the cap’s mesh if a cap is present. The colliders are used to calculate the shielding boundary for moduleCargoBay

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/3711a54f-8b32-4ec0-b6ad-d945d59b6143)

For ease of setting up I keep the parent empty game object for each element right at the very bottom.

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/00f8362e-f5bd-4a93-b7e5-ca02a2e603d5)

## Config

To set up the cfg you can take a look at the BDB configs as an example.
https://github.com/CobaltWolf/Bluedog-Design-Bureau/blob/c197415ea74c9ec7e220d0d5a0919497b90b0f0d/Gamedata/Bluedog_DB/Parts/SAF_Fairings/bluedog_Titan3E_PLF_SAF.cfg#L107

```
    MODULE
      {
          name = ModuleSimpleAdjustableFairing

          segmentLength = 2.62615
          maxSegments = 8
          numSlices = 2

          deploySpeed = 10

          shieldingCenter = 0, 3.91232, 0
          shieldingBaseRadius = 4.86

          editorOpenOffset = 7.5, 0, 0
	        stagingToggleEnabledEditor = true

          WALL_BASE //4.48095
          {
              transformName = 3EWallbase
              enabled = true
              mass = 0.184
              CoM = 0.65, 3.1876, 0
              rootOffset = 0, 0.94768, 0
          }

          WALL //2.62615
          {
              transformName = 3EWall
              mass = 0.107
              CoM = 0.65, 6.71953, 0
              rootOffset = 0, 5.42863, 0
          }

          CONE //3.09977
          {
              transformName = 3ECone
              mass = 0.089
              CoM = 0.65, 6.73, 0
              rootOffset = 0, 5.42863, 0
          }
          CAP
          {
              transformName = 3ECap
              mass = 0.001
              CoM = 0, 8.5284, 0
              rootOffset = 0, 8.5284, 0
          }
      }
```

The fairing base and the fairing itself can be the same .mu or it can be separate. SAF is fine with that. (however for B9 part variants the fairings all need to be a single mu currently).

segmentLength - is the length of the wall if present

maxSegments - is the limit on how long the user can make the fairing.

numSlices - whether the fairing splits into 2 or 3 etc

shieldingBaseRadius - This one is important. It is the RADIUS such that the entire fairing at its MINIMUM size (including the base) is enclosed within that circle. For a fairing with no wallbase and a cone its just the height of the base + cone. For something with a wallbase and cap its the height of the base+wallbase+cone+cap etc. The wall is never included in this since they are always optional.

![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/12146a2e-2ac0-43af-9953-4c038242145a)

shieldingCenter - the central position of said circle as an offset from the root of the fairing base.
The fairing will provide shielding within this radius up to the bounds set by the colliders. The radius of course increases in game when wall segments are added.
editorOpenOffset - When the exploded view is selected in the VAB, how far the fairing sides move always
For each of the element nodes

```
WALL_BASE
{
    transformName = Name of your game object
    enabled = true // not needed unless doing b9 switching, is true by default
    mass = 0.184 // mass of this piece. will be multiplied by number of slices
    CoM = 0.65, 3.1876, 0 // position of COM of that element relative to the root object. Also determines the direction it deploys in. for the X value I take half the fairing radius.
    rootOffset = 0, 0.94768, 0 // position of the game object relative to the root of the fairing base.
}
```

### Note on rootOffset

for cones and walls, if a wallbase is not present, this value is the position of each right above the rim of the fairing base. it should be the same value. dont take the position of the cone on top of the wall. (This is why I recommend making the root of the fairing base precisely where the fairing begins. It reduces the number of precise measurements and maths you need to perform and speeds up writing the config.)
if a wallbase is present, this is the position right above the wallbase (since its always present)
for caps, its the position of the cone plus height of the cone


### ModuleCargoBay

In addition to the SAF module, there needs to be a moduleCargoBay. Make sure the deploy module index of moduleCargoBay indexes the SAF module (very important). The index is the order of modules in your cfg starting from 0. If your SAF module is the first in the config, the index =0.
Keep the radius to the max horizontal radius of the fairing (not important, get overridden by the shielding radius in the SAF module)


## Fixing Normals

Cutting a cylinder in half results in incorrect vertex normals along the edge seam. When the two halves are put together the shading will not look like 2 halves of a smooth cylinder. Custom normals must be used to get this to look perfect.

If using blender, suggest using the DataTransfer modifier to transfer the normals from an uncut version of the mesh.

## B9partSwitch Mesh variants


For B9 switching, a transform needs to be created for each element, (cone, wallbase etc). The mesh transforms being switched must be children of these top level transforms representing the basic elements. The top level transforms, defined in the SAF module itself, Cap, Cone, Wall Wallbase must not be switched via B9.

Example hierarchy:
![Untitled](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/71565169-2322-4c10-9a00-7d23a03a20e2)

The module switching feature of B9partSwitch is required to accomplish fairing switches. A sample config:

https://github.com/CobaltWolf/Bluedog-Design-Bureau/blob/master/Gamedata/Bluedog_DB/Parts/SAF_Fairings/bluedog_DCSS_2p5mFairing_SAF.cfg

Simply switch the mesh transforms as required and swap the values for segment length, shielding center, shielding base radius and the individual mass, CoM and rootOffset for each element within each subtype as required. 


