If you have written a custom shader or need to get it in-game, it can be a daunting process but is actually relatively simple, albeit precise. Note: This guide assumes you already have a finished shader and only need to export it from Unity, and will not teach you how to write shaders.

## Prerequisites
* An installation of Unity 2019.4.18f1
* A .shader file in a unity project

## Project Settings
It is heavily recommended to adjust your project settings to enable one AssetBundle to work on Windows, Mac, and Linux. Open your project settings via Edit > Project Settings and navigate to the "Player" tab. Under "Other Settings," uncheck "Auto Graphics API for Windows". Click the + symbol underneath the list that appears and add "OpenGLCore." Unity will now generate an OpenGL version of the shader when compiling the AssetBundle, enablign a WIndows bundle to work on all platforms.

Note: These instructions were developed and tested on Windows, so you may need to adjust if you use Mac OS or Linux.

## Creating an AssetBundle
Select your shader in the assets panel and find the "Asset Labels" section at the bottom of the Inspector. Click "None" next to "AssetBundle", and then "New" in the dropdown menu. 

![image](https://github.com/user-attachments/assets/2739e476-941c-4347-8b09-7e863f88d868)

Give it a sensible name, this doesn't really matter but being descriptive will help. The AssetBundle has now been created and your shader added to it.

## Building AssetBundles
There are multiple ways to do this, including manually writing an exporter script, but for the sake of effort I will showcase the AssetBundle Browser package, obtained from the Unity Package Manager.

Go to Window > Package Manager and search for "AssetBundle". There should only be one result, and install it.

![image](https://github.com/user-attachments/assets/9bd65828-661f-479c-8917-fa40be0722e6)

Note: Asset Bundle Browser can also be used to create/delete bundles and add/remove assets from them, and you may find this easier than the dropdown.

Open it with Window > Asset Bundle Browser. You should see the AssetBundle you have just created and your shader attached to it.

![image](https://github.com/user-attachments/assets/07b3d9a6-2ea4-4fa3-a79b-c99dc4165359)

If you do not, add them via Browser by dragging assets into the bundle or right-clicking the left side of the window and selecting "Add New Bundle."

![image](https://github.com/user-attachments/assets/77eeeebb-f5d2-4c5d-8539-80ba6ba6313b)

Navigate to the "Build" tab and click "Build" at the bottom.

In a folder browser, find the folder "[Your Project]/AssetBundles/StandaloneWindows" if you used the default export location (this could be different based on your OS). There should be a file with the same name as your AssetBundle and no file extension. This is the bundle that must be loaded into the game.

To see how to get the shader into KSP, see [the next guide](https://github.com/the-dev-hole/the_ksp_1_modding_bible/wiki/Adding-Custom-Shaders).