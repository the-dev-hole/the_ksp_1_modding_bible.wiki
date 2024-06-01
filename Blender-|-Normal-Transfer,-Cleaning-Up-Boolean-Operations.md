# The Scenario

A boolean cut onto a shape has left a bit of a mess, artifacts around the cut, produing tesselation shading issues on the smooth mesh.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/bad67514-7d61-4f67-9e5a-75028e1eca3d)

## The solution Pt. 1
### Clean up your mess.
A good first approach is to manually cleanup the mesh yourself - this will reduce harsh automatic tesselations.


This may be sufficient in itself, and you can stop at this step.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/095f3af4-e930-4dfe-a010-864864c5d5d0)

However, even all the manual cleanup in the world cannot fix every shading issue.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/aa2587d4-8b90-42e4-be93-e419c9f60e9e)

## The solution Pt. 2
### Prepare a clean surface for a normal transfer.
What we'll instead do, is transfer the normals from a clean version of the mesh, before the cut was made. The top and bottom faces of this should be deleted - we just want the plain surface of the cleanup area.


This should be in the exact same spot as your cut mesh (it's probably easier to create it before you make the cut), but it can then be hidden.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/5e2d14af-a711-4422-867d-09382d981930)



First, select the boundaries of the area we are going to apply the transfer to, and do an edge split. This ensures the normal transfer is only affecting an isolated surface.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/fab1ffb9-5160-4428-b7b5-b58160425879)


Select the faces of the surface that the transfer will be applied to, then assign them to a new group.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/87d8c210-49ab-447c-83d9-30930e3609e1)

## The Solution Pt. 3
### Do the normal transfer.


Apply a data transfer modifier to the cut mesh. This should use the clean mesh as the source, and only affect the group you assigned the previous faces to - this ensures that only the selected faces are cleaned up. 


Set the mode to "Face Corner Data" and the secondary mode to "Custom Normals".


"Nearest face interpolated" means that each vertex will take the normal of the closest matching vertex on the clean mesh - which is why it was important to delete the top and bottom faces of the clean mesh.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/ef458de3-9ac8-4c4c-8ec2-dc41831f9039)


Apply the data transfer.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/bbea6d74-ba6f-447a-a170-9acd042da8e8)


The cut mesh should now have clean normals.


![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/726ac8fa-052d-44b1-84a0-18cc1a59a6c7)


