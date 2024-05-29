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
Make sure your heightmap is fully normalised (i.e. it goes all the way from total black 0 to total white 255), then apply a deformity offset in `VertexHeightMap`

The offset will be: `offset = -1 * (deformity * travel)` where `travel` is the % of the way you want the ocean level up the heightmap (e.g. a travel of 0.5 would be at exactly 50% grey on the height map)

```
VertexHeightMap
{
	map = Knapper/kop_data/homeworld_height.dds
	offset = -1500
	deformity = 6000
	scaleDeformityByRadius = False
	order = 99
	enabled = True
	name = _Height
}
```

### Ocean Height Alternative (Credit, Pkmniako)
Requirements:
- $h_{max}$: Altitude of the highest peak in meters, which will be located in those pixels in your heightmap which are pure white. This parameter is up to you. Make your highest peak 1 meter! Make it 10 km!
- $X \in [0, 255]$: At what pixel value you want to have the ocean shore. That means that in the heightmap, for every pixel which color is $\le X$ it will be in water. I recommend using a whole value and adding $0.5$ to it, so the shore lies between two pixel colors

Calculations:
- $r = \frac{h_{max}}{255 - X}$
- VertexHeightMap `offset` will be $-(X·r)$
- VertexHeightMap `deformity` will be $255·r$

```
def a(h_max, X):
  r = h_max/(255-X)
  offset = -(X * r)
  deformity = 255 * r
  h_max_2 = deformity+offset
  print(f"offset: {offset}m, deformity: {deformity}m, max height: {h_max_2}")
```

Additional notes:
- The deepest point in the ocean will be the `offset` parameter
- I haven't done oceans in a while, make sure to check the math is correct

# Biome Map
## Biome Map, General
### Specifications
A biome map should be an 8-bits/channel RGB image. Each unique colour on the image represents an individual biome, therefore it's important that no aliasing is used on the map, only solid pixels of one colour should be used.

![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/7f6ce85d-9e44-45de-89d7-370408f94b5b)
![image](https://github.com/the-dev-hole/the_ksp_1_modding_bible/assets/17407129/634d7745-3cc9-4e0e-a992-5dbe97158cf3)



