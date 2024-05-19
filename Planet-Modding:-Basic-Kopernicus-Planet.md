# Getting Started
## Remove Stock Bodies
The following ModuleManager patch will remove all stock bodies.
It should be saved to the same directory as the planet mod, replacing `MyPlanetMod` with the appropriate name.
```
@Kopernicus:FOR[MyPlanetMod]
{
    !Body[Sun] {}
    !Body[Kerbin] {}
    !Body[Moho] {}
    !Body[Duna] {}
    !Body[Eve] {}
    !Body[Ike] {}
    !Body[Gilly] {}
    !Body[Mun] {}
    !Body[Minmus] {}
    !Body[Jool] {}
    !Body[Eeloo] {}
    !Body[Laythe] {}
    !Body[Vall] {}
    !Body[Tylo] {}
    !Body[Bop] {}
    !Body[Pol] {}
    !Body[Dres] {}
}
```

# Height Map
## Height Map, General
### Specifications
By default, the heightmap should be an 8-bits/channel greyscale image.
The height map represents the terrain of the Kopernicus body, from black (lowest point) to white (highest point).

![voGUwDS](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/63640cfa-2fa5-4118-a121-475afc1b5fc5)

# Colour Map
## Colour Map, General
### Specifications
By default, the colour map should be an 8-bits/channel RGB. RGBA should be used if an alpha map is required (for oceans).
### Gradient Map
One way to produce a colour map, is to take the height map and apply a gradient mapping.
A gradient map is set by mapping points along the gradient from darkest to lightest (e.g. at 25% of the way, it should be this shade of green).
![ejxZToL](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/67ffbb64-1555-4688-a52e-3122fc5aebee)
![2yBkdQi](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/8e4d451a-4286-4867-b026-e83389ab843b)
## Colour Map, Ocean
### Ocean Alpha Channel
The ocean is denoted on the colour map by the alpha channel (1.0 = ocean, 0.0 = not ocean).
![Hm7g5ss](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/984aa881-a58a-40c0-9779-0fa7ef68809f)
### Ocean Height
The height of the ocean is determined by the offset of the final mesh.

# Biome Map
## Biome Map, General
### Specifications
A biome map should be an 8-bits/channel RGB image. Each unique colour on the image represents an individual biome, therefore it's important that no aliasing is used on the map, only solid pixels of one colour should be used.

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/7f6ce85d-9e44-45de-89d7-370408f94b5b)
![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/634d7745-3cc9-4e0e-a992-5dbe97158cf3)



