### This assumes you have already exported your shader from Unity according to [the previous shader guide](https://github.com/the-dev-hole/the_ksp_1_modding_bible/wiki/Shader-Compilation).

Now that your shader has been compiled and exported into an AssetBundle you need the game to load it. This will require either some amount of plugin code to load it manually or the use of another mod to do the loading for you. Kopernicus and TexturesUnlimited can do this, but for projects that do not wish to depend on either, Shabby is recommended. 

Shabby is a shader loader plugin written by taniwha for ease of use. It will automatically load all AssetBundles in the GameData folder or a child of it that have the `.shab` extension. If a reference to the shader is required in a plugin, add Shabby as a hard dependency and use `Shabby.Shabby.FindShader(myShaderName);` to obtain a `Shader` object, where `myShaderName` is the name of your shader as defined in the source file. 

![image](https://github.com/user-attachments/assets/ee4751b8-fca6-4ce3-ac2f-12560658f70e)

![image](https://github.com/user-attachments/assets/f100cb7b-c8b8-486f-bd9b-af3c402699a1)
