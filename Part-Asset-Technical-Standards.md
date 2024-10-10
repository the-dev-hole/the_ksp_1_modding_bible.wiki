This is an unofficial specification of model & texture technical standards based on observations of existing models and standards, consolidated onto one page.

Blank boxes denote no data collected so far—contributions appreciated!

# Definitions
* **Texel density**: The relative resolution of textures, usually given in pixels per metre (px/m).
* **Radial size**: Size category/diameter of the part.
* **Radial segment counts**: Number of segments that make up a circle or cylinder of this radial size. Usually a multiple of 12.
* **Minimum detail size**: Typical smallest length of an edge in the mesh. Any smaller details should be done as part of a normal map instead.

## Engine-specific
* **Typical polycount**: Typical number of triangles in a given variant. Measured by importing a model into Blender using Taniwah's .mu addon, and reading the triangle count. If multiple variants exist, all other meshes are hidden to limit the count to just the default variant.\
* **Engine shroud thickness**: Typical thickness of engine boattails or autoshrouds.
* **Engine shroud bevel**: Typical bevel applied to the top and bottom rims of an engine autoshroud. Given as a height × depth dimension.
* **Ring thickness**: Typical thickness of the engine mounting ring.
* **Ring height**: Typical height of the engine mounting ring.
* **Ring strut radius**: Typical radius of round strut connectors found on many engine ring mounts.
* **Ring truss sides**: Typical segment count for round struts found on many engine ring mounts.

# Radial sizes

### Radial segment counts

| Radial size    | Segment count | Bulkhead Profile | Usage (examples)|
|----------------|---------------|----------------|---------------|
| 0.3125m         | 24            | size00        | Modded (BDB) |
| 0.625m          | 24            | size0         | Stock |
| 0.9375m         | 24            | size0p5       | Modded (BDB, KODS) |
| 1.25m           | 24            | size1         | Stock |
| 1.5m            | 24            | size1p2       | Modded (BDB Gemini, Thor/Delta) |
| 1.625m          | 24            | size1p3       | Modded (Tantares Soyuz) |
| 1.875m          | 24            | size1p5       | Making History DLC\* |
| 2.25m           | 24            | size1p8       | Modded (Tantares, Photon Corp SSRBs) |
| 2.5m            | 24            | size2         | Stock |
| 2.75m            | 24            | size2 p2        | Modded (Boring Crew Services)|
| 3.125m          | 24            | size2p5       | Modded (BDB, ORANGES, KODS) |
| 3.5m            | 24            |               | Modded (uncommon use) |
| 3.75m           | 24            | size3         | Stock |
| 4.25m           | 36†           | size3p4       | Modded (BDB)|
| 4.375m‡         | 48            |               | Modded (uncommon use) |
| 5m              | 48§          | size4         | Making History DLC |
| 6.25m           | 48            | size4p5/size5 | Modded (BDB/Tantares) |
| 7.5m            | 48            | size5/size6 | Modded (NFLV/Tantares) |

Note: Some bulkhead profile standards break down at large sizes, sometimes being "next logical size up" vs the standard set by stock sizes 1-4 of "multiples of 1.25"

\* 1.875m was a very common community size before the Making History DLC introduced it officially.

† 4.25m was introduced in BDB. The unusual segment count of 36 was used to fit in with KSP2 standards with the expectation they would be ported.

‡ The very close diameters of 4.375m and 4.25m exist due to a long-winded, tragic lack of coordination. It is recommended to use 4.25m going forward.

§ 5m was a common community size before being officially introduced in the Making History DLC. The community standard had been 48 sides while Squad made the MH parts at 24 sides. It is strongly recommended to use the community standard of 48 sides.


# Restock
Covers general (re)stockalike standards as observed from the Restock and Restock Plus projects. These should be treated as a general quality baseline of KSP parts done in a stockalike style. The official Restock technical standard can be found [here](https://github.com/PorktoberRevolution/ReStocked/wiki/Technical-Standards).

## Texel density
* Minimum 200px/m
* Maximum 300px/m

## General model
* **Minimum detail size**: ~1.5cm
* **Minimum segment count (round profiles)**: 6
* **Minimum segment count (hard-edge profiles)**: 4

### Radial segment counts

| Radial size(s) | Segment count |
|----------------|---------------|
| 0.625m—3.75m   | 24            |
| 5.0m & up      | 48            |

## Engines

| Radial size | Typical polycount |
|-------------|-------------------|
| 0.625m      |                   |
| 1.25m       |                   |
| 1.875m      | < 11,000          |
| 2.5m        | < 16,000          |
| 3.75m       |                   |
| 5.00m       |                   |
| 7.5m        |                   |

# PKMC-suite
Encompassing all of Nertea’s Post Kerbin Mining Corporation, Near Future Technologies, and CryoEngines mod packs. Higher detail than their Restock counterparts, with denser textures and detail.

## Texel density
* Minimum 250px/m
* Typical 300-350px/m
* Maximum 400px/m

## General model
* Minimum detail size: ~1.0cm
* **Minimum segment count (round profiles)**: 6
* **Minimum segment count (hard-edge profiles)**: 4

### Radial segment counts

| Radial size(s) | Segment count |
|----------------|---------------|
| 0.625m—3.75m   | 24            |
| 5.0m & up      | 48            |

## Engines

| Radial size | Typical polycount | Shroud thickness | Shroud bevel | Ring thickness | Ring height | Ring truss radius | Ring truss sides |
|-------------|-------------------|------------------|--------------|----------------|-------------|-------------------|------------------|
| 0.625m      | < 5,000           | ~3cm             | None         |~5.5cm          | 9.0cm       | ~1.2cm            | 6                |
| 1.25m       | < 8,000           | ~6cm             | None         | 10.0cm         | 12.5cm      | ~2.5cm            | 6                |
| 1.875m      | < 12,000          | ~10cm            | None         | 12.5cm         | 20.0cm      | ~3.5cm            | 8                |
| 2.5m        | < 25,000          | ~12cm            | ~4×4cm       | 16.0cm         | 20.0cm      | ~3.5cm            | 8                |
| 3.75m       | < 30,000          | ~12cm            | ~2×10cm      | 16.0cm         | 22.0cm      | ~4.0cm            | 8                |
| 5.0m        |                   |                  |              |                |             |                   |                  |
| 7.5m        |                   |                  |              |                |             |                   |                  |

# Bluedog Design Bureau
Extremely large part pack (over 1000 parts) focusing on historical US rockets and spacecraft. Strict adherence to texel density standards and lot of UV tricks are used to try to maximise efficiency as far as possible.

## Texel density
* 200px/m for most rockets and engines
* 300px/m for space probes, science parts and capsules/service modules.

In order to represent the proportions of historical rockets, new part diameters not extant in stock are used in BDB and other historical mods. The general rule of thumb is to scale down real world dimensions by a factor of 0.625x and then round to the nearest stock or community standard diameter.

### Radial segment counts

| Radial size    | Segment count |
|----------------|---------------|
| 0.3125m         | 24            |
| 0.625m          | 24            |
| 0.9375m         | 24            |
| 1.25m           | 24            |
| 1.5m            | 24            |
| 1.875m          | 24            |
| 2.5m            | 24            |
| 3.125m          | 24            |
| 3.75m     | 24            |
| 4.25m     | 36            |
| 6.25m     | 48            |