## Orientation
When exporting an IVA from unity, it needs to have a particular orientation.

The root object (with part tools):
No rotation.

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/7b093893-23f8-4004-a5a6-fe3edcbaa3b0)

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/beb514cc-7f20-481a-b959-ae99f76e2e02)

The rotation container object:

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/7b9e060c-1e75-45fd-86b3-dc1dc6838d06)

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/0fc01294-2938-4d1c-92af-0dcb3c27462c)

The actual mesh of the IVA:
![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/e8f74fde-a11c-4064-b6f2-1aa44e0ece0b)


## Layer
All meshes need to be on the "Kerbals" layer, layer 16.
![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/b0a146cc-7da1-47b8-94d4-1856ed1208e0)

## Seating

There are a few options for adding seats.  At the end of the day, a seat is an InternalSeat module.

### Baked-in (stock method)

An empty transform should be added for each "seat" where a kerbal will sit. Taking note of the name for the config. This is roughly at the centre of the kerbal's butt front-back, and at the bottom of their feet up-down.

Because of the way prop chairs are designed, if you (temporarily) child the seat transform to a prop chair, and make sure all of its position values are 0, this should be correct. Make sure to unchild it before export!

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/b5b4ed2b-1a6c-4316-87bd-2a33c2fd58f1)
![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/6eab004f-3f41-4d66-ae0b-1fe148cd236d)

### PROP method (easier)

You can create `PROP`s that contain `InternalSeat` modules directly inside them, then just place these in the IVA like normal.  For example, FreeIva creates a copy of the stock Seat_Passenger prop and adds a module to it: https://github.com/FirstPersonKSP/FreeIva/blob/main/GameData/FreeIva/Props/Seat_Passenger.cfg

## Props
Props can be spawned from the part tools window (tools > KSP Part Tools). The need to be a child of the rotation container object.

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/3f502b1e-acf7-42cc-b226-b6e16cdd0036)


## Export
The mesh of the IVA is exported like any standard part mesh, with part tools.
To export the props, you need to copy an internal space script from one of the existing IVAs (you can spawn these from part tools with the "Spaces" tab)

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/787c30e4-54f2-42f8-9a67-bc0462be7815)


This script will export a prop config to the directory set:

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/a663a7b8-c3f6-4504-9593-f67deb0bd96e)


