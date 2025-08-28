This is intended to be a quick start guide for setting up the development environment for creating custom parts for Kerbal Space Program, and exporting a part for the game.

# Installation and setup

## 1. Install Unity 2019.4.18f1

Install [Unity 2019.4.18f1](https://unity.com/releases/editor/whats-new/2019.4.18) along with the Unity Hub. This is the version of the Unity Engine that KSP 1.12.x is built on. Even if you have the Unity Hub installed, you will likely need to manually navigate to Unity's release archive (the link above) as it is an older version.


## 2. Download KSP Part Tools

This is the development kit provided by Squad to create 3D models and parts in the game, IVAs, and KSPedia pages. You can download the package from [this thread on the forum](https://forum.kerbalspaceprogram.com/topic/160487-official-parttools/). Due to the recent instability of the forums, however, a 
[mirror version is available on this modding bible](https://github.com/user-attachments/files/18789940/PartTools_AssetBundles_2019.4.18f1.zip) as well.


## 3. Create a new project.

In the Unity Hub, ensure the version of Unity is correct (2019.4.18f1), and create a new project based off of the 3D (Built-In Render Pipeline) template. It's common to have one master project for all KSP modding needs, and using different scenes in-engine to separate different mods/projects.

<img width="480" alt="Unity Hub with Unity 2019.4.18f1 and '3D (Built-In Render Pipeline)' selected" src="https://github.com/user-attachments/assets/f456c26f-98e5-4f50-bfa5-8d9fd533b1cb">


## 4. Replace the default TextMeshPro package.

Courtesy of [Well's guide](https://discord.com/channels/206181796164009984/206472058228572162/1114261274356875274), we need to roll back a dependency used by Part Tools. First, download the [TextMeshPro 1.0.56](https://archive.org/download/text-mesh-pro-release-1.0.56.2017.3.0b-2-dll-only/TextMesh_Pro_-_Release_1.0.56.2017.3.0b2_dll_only.unitypackage) asset package.

In Unity Editor, uninstall the built-in TextMeshPro package by going to **Window > Package Manager**, finding **TextMeshPro** and uninstalling it. Once uninstallation is complete, go to **Assets > Import Package > Custom package...** and import the TextMeshPro package downloaded from the above link.


## 5. Import the PartTools package.

In Unity, go to **Assets > Import Package > Custom package...** and select to the extracted `PartTools_PackageForModders.unitypackage` item. Import all assets when prompted. If errors appear, double-check your TextMeshPro package as per step 4.

In the Assets window, navigate to **📂Assets/Plugins/KSPAssets** and select **KSPAssetCompiler.dll**. With the file selected, use the Inspector window to check if **Validate References** is disabled. If it is ticked, untick it.


## 6. Set up PartTools in the project.

In Unity, go to **Tools > KSP Part Tools** to enable the Part Tools window, and position it somewhere convenient for yourself. Click **Set Data Dir** and navigate to your GameData folder for your KSP install.

Close your project and restart Unity. Once reopened, the development environment is set-up and ready for parts.