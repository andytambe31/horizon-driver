# Horizon Drive: asset and licence manifest

Checked 29 December 2026 against the files on disk. This is a record of evidence, not legal advice.

**Scope.** All 37 files in `assets/` (excluding `assets/raw/`), plus the code loaded at runtime. No font files ship: signs and number plates are drawn in code with fonts already on the player's machine.

**Sound.** `assets/audio` (added later the same day) is made only from CC0 and CC BY recordings. Every clip, its author and its licence are listed in [SOUND_CREDITS.md](SOUND_CREDITS.md), and the CC BY authors are named on the game's Credits page.

**How it was checked.**
- The 3D car sources carry author, licence and URL inside the file (`asset.extras` or `asset.copyright`).
- The 35 files present on the first pass were rebuilt from the recorded sources or scripts and came out byte for byte identical. For the 16 tree images this proves only the last step (raw atlas to WebP); the earlier step, `tools/bake_trees.html`, was read but not re-run.
- `surf_c.*.bc3.gz` and `surf_n.*.bc3.gz` (`low`: every level but the sharpest, loaded before the menu; `top`: the sharpest, loaded after it) came later and hold layers 0 to 19 below, compressed for the graphics chip. They were not part of that rebuild check.
- The three `wear_*.webp` files were added while this was being written. Their script reads no image or model files.

## Licences used

| Licence | Credit required | Redistribution, including changed versions | Text |
|---|---|---|---|
| CC BY 4.0 | **Yes**: author, source link, licence link, and a note that changes were made | Yes, including commercial | https://creativecommons.org/licenses/by/4.0/ |
| CC0 1.0 | No (credit given anyway) | Yes, including commercial | https://creativecommons.org/publicdomain/zero/1.0/ |
| MIT | Keep the copyright and licence notice with any copy | Yes, including commercial | https://opensource.org/license/mit |

Site terms: [Poly Haven](https://polyhaven.com/license), [ambientCG](https://docs.ambientcg.com/license/).

## 1. Cars (CC BY 4.0, credit required, redistribution allowed)

### `sedan.glb`, `sedan_lod.glb`: player sedan ("Aldren S6") and its traffic versions
- **Source:** "Mercedes E Class W212", https://sketchfab.com/3d-models/mercedes-e-class-w212-119c5e10733142b197aa53b86f6aeb04
- **Author:** Peter_D, https://sketchfab.com/better_peter
- **Evidence:** embedded in the source file; the Sketchfab page still shows the same author and licence.
- **Changes** (`tools/bake_sedan.mjs`): badge geometry removed and the grille filled in, some parts dropped, simplified, textures resized and partly replaced, split into moving parts, renamed in the game.

### `gt.glb`: player GT ("Meridian RS")
- **Source:** "Car Concept", https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CarConcept
- **Author:** Eric Chadwick, © 2024 Darmstadt Graphics Group GmbH. The source README says it began as a CC0 model by Unity Fan.
- **Evidence:** embedded copyright in the source file, and the source README.
- **Changes:** emblem and licence plate parts removed, all textures removed (including those with Khronos logos), simplified, rescaled in the game. The bake script is `car.mjs`, which is not in `tools/` (see Known issues).

### `traffic.glb`, `traffic.webp`, `traffic.json`: ten traffic vehicles
- **Author of all ten:** Daniel Zhabotinsky, https://sketchfab.com/DanielZhabotinsky
- **Evidence:** embedded in each source file and copied to `traffic.json` under `credits`. Nine are still listed on Sketchfab as CC BY; the box truck is not (see Known issues).
- **Changes** (`tools/bake_traffic.mjs`): interiors, badges and some hidden parts removed, simplified to three levels of detail, rescaled and turned, colour textures resized to 512 px and packed into one image. `traffic.json` holds measurements made by the script.

| In game | Title when downloaded | Title on Sketchfab now | Source |
|---|---|---|---|
| suv | Generic SUV - Low poly model | Urban '10 | https://sketchfab.com/3d-models/generic-suv-low-poly-model-2866efdfa943484391ef8313768e074d |
| pickup | Generic 90s light pickup - Low poly model | Conquer '89 Pickup | https://sketchfab.com/3d-models/generic-90s-light-pickup-low-poly-model-6c48c94be8974dc7a5932f697c0ba68f |
| coupe | '07 Generic Coupe - Low poly model | Sigil '07 | https://sketchfab.com/3d-models/07-generic-coupe-low-poly-model-22abe5284d4c4b55920b8462eb24a8c1 |
| box | Light Box Truck - Low poly model | Not found | https://sketchfab.com/3d-models/light-box-truck-low-poly-model-cbc508a5ad424d79b2f2c8a3de7e1cd3 |
| truck | Light Commercial Truck '07- Low poly model | LCT 3000 '07 | https://sketchfab.com/3d-models/light-commercial-truck-07-low-poly-model-3be03b6a43aa41898c9ca806b8787052 |
| sedan | Generic sedan 2010 - Low poly model | Kiri '10 | https://sketchfab.com/3d-models/generic-sedan-2010-low-poly-model-7fd6e15785fa4aa9bfd6e31eb7c97ba6 |
| hatch | Modern Hatchback - Low Poly model | Ace '11 | https://sketchfab.com/3d-models/modern-hatchback-low-poly-model-055ff8a21b8d4d279debca089e2fafcd |
| wagon | '80s Generic USA Station wagon - Low poly model | Fairheaven SW '84 | https://sketchfab.com/3d-models/80s-generic-usa-station-wagon-low-poly-model-aa0becb6e854422596cac6b21bf79787 |
| classic | 80s Generic midsize sedan - Low poly model | Fairheaven LT '80 | https://sketchfab.com/3d-models/80s-generic-midsize-sedan-low-poly-model-e2678da920cc4be68dbc193727919ffb |
| older | 80 American Sedan - Low poly model | Negotiator '80 | https://sketchfab.com/3d-models/80-american-sedan-low-poly-model-892b2684fb37442299bfad9222cf331c |

## 2. Props (Poly Haven, CC0, no credit required, redistribution allowed)

Trees are no longer pictures of scanned trees. Since 30 December 2026 all seven kinds are grown and painted by `src/33_trees.js` (own work); the seventeen files baked from four Poly Haven trees left the repository with that change.

| Files | Source | Authors |
|---|---|---|
| `prop_fern_col.webp` | https://polyhaven.com/a/fern_02 | Rob Tuytel, Rico Cilliers |
| `prop_rock_col.webp`, `prop_rock_nor.webp` | https://polyhaven.com/a/rock_moss_set_01 | Kless Gyzen |
| `prop_stump_col.webp`, `prop_stump_nor.webp` | https://polyhaven.com/a/tree_stump_01 | Rob Tuytel |
| `props.json` | Geometry of the fern, rock and stump above | As above |

**Changes.** Props (`tools/bake_props.mjs`): one variant taken from each set, simplified to three levels, textures converted to WebP.

## 3. Ground, road and wall surfaces (Poly Haven, CC0, no credit required, redistribution allowed)

`surf_c.low/top.bc3.gz` (colour) and `surf_n.low/top.bc3.gz` (normal and roughness) hold all 20 surfaces below. `surf_color.webp` and `surf_nrm.webp` are the fallback:

| Layer | Source | Authors |
|---|---|---|
| 0 | https://polyhaven.com/a/tarred_gravel | Dimitrios Savva |
| 1 | https://polyhaven.com/a/asphalt_02 | Rob Tuytel |
| 2 | https://polyhaven.com/a/concrete_floor_worn_001 | Dimitrios Savva, Rico Cilliers |
| 3 | https://polyhaven.com/a/red_brick | Rob Tuytel |
| 4 | https://polyhaven.com/a/brown_brick_02 | Rob Tuytel |
| 5 | https://polyhaven.com/a/exterior_wall_cladding | Charlotte Baglioni |
| 6 | https://polyhaven.com/a/concrete_wall_008 | Charlotte Baglioni, Dario Barresi |
| 7 | https://polyhaven.com/a/weathered_plank_siding | Dimitrios Savva |
| 8 | https://polyhaven.com/a/grey_roof_01 | Rob Tuytel |
| 9 | https://polyhaven.com/a/leafy_grass | Charlotte Baglioni |
| 10 | https://polyhaven.com/a/withered_grass | Charlotte Baglioni |
| 11 | https://polyhaven.com/a/forest_leaves_02 | Rob Tuytel |
| 12 | https://polyhaven.com/a/rock_face_03 | Dario Barresi, Rico Cilliers |
| 13 | https://polyhaven.com/a/gravel_floor_02 | Dimitrios Savva, Jenelle van Heerden |
| 14 | https://polyhaven.com/a/pine_bark | Dimitrios Savva |
| 15 | https://polyhaven.com/a/forest_ground_04 | Rob Tuytel, Rico Cilliers |
| 16 | https://polyhaven.com/a/green_metal_rust | Rob Tuytel |
| 17 | https://polyhaven.com/a/rusty_metal_02 | Rob Tuytel |
| 18 | https://polyhaven.com/a/wood_peeling_paint_weathered | Rob Tuytel, Dimitrios Savva |
| 19 | https://polyhaven.com/a/corrugated_iron_02 | Jenelle van Heerden, Sergej Majboroda |

**Changes** (`tools/bake_src/surf2.mjs`): resized, shadowing multiplied into colour, normal and roughness packed together.

## 4. Foliage (ambientCG, CC0, no credit required, redistribution allowed)

`foliage.webp` is assembled from https://ambientcg.com/a/LeafSet024 (broad leaves) and https://ambientcg.com/a/LeafSet019 (fir). Author: ambientCG.

**Changes** (`bake.mjs`, not in `tools/`): leaves cut out, recoloured and arranged into sprays and distant trees; twigs drawn by the script.

## 5. Weathering masks (made for this project)

`wear_road.webp`, `wear_wall.webp`, `wear_ground.webp` are generated from seeded noise by `tools/bake_wear.mjs`. No third-party source, so no third-party licence or credit applies.

## 5b. Map data (public domain, no credit required)

| Data | Source | Used for |
|---|---|---|
| Street centre lines | US Census Bureau, TIGER/Line | Street plan in `src/geo.js` |
| Ground elevation | US Geological Survey, 3D Elevation Program | Hills and road grades in `src/geo.js` |

Both are works of the US government. The game thanks them in its credits by choice.

## 6. Code loaded at runtime (MIT, redistribution allowed)

Stored in `vendor/three` with checksums and loaded from there; nothing is fetched from the network. The links show where the copies came from. Keep the licence notices.

| Module | Source | Copyright |
|---|---|---|
| `three.module.js` | https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js | © 2010-2023 three.js authors |
| `GLTFLoader.js` and the `BufferGeometryUtils.js` it imports | https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/loaders/GLTFLoader.js | © 2010-2023 three.js authors |
| `meshopt_decoder.module.js` (meshoptimizer 0.18) | https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/libs/meshopt_decoder.module.js | © 2016-2022 Arseny Kapoulkine |

Licence: https://github.com/mrdoob/three.js/blob/r160/LICENSE. No changes to the files; the game patches some Three.js shaders while running.

## Credits text (ready to use)

```
HORIZON DRIVE: CREDITS

Cars, used under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
All were modified for this game: simplified, with badges and some parts removed.

Player sedan based on "Mercedes E Class W212" by Peter_D
  https://sketchfab.com/3d-models/mercedes-e-class-w212-119c5e10733142b197aa53b86f6aeb04
Player GT based on "Car Concept" by Eric Chadwick, (c) 2024 Darmstadt Graphics Group GmbH
  https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/CarConcept
Traffic vehicles by Daniel Zhabotinsky (https://sketchfab.com/DanielZhabotinsky)
  Generic SUV - Low poly model
    https://sketchfab.com/3d-models/generic-suv-low-poly-model-2866efdfa943484391ef8313768e074d
  Generic 90s light pickup - Low poly model
    https://sketchfab.com/3d-models/generic-90s-light-pickup-low-poly-model-6c48c94be8974dc7a5932f697c0ba68f
  '07 Generic Coupe - Low poly model
    https://sketchfab.com/3d-models/07-generic-coupe-low-poly-model-22abe5284d4c4b55920b8462eb24a8c1
  Light Box Truck - Low poly model
    https://sketchfab.com/3d-models/light-box-truck-low-poly-model-cbc508a5ad424d79b2f2c8a3de7e1cd3
  Light Commercial Truck '07- Low poly model
    https://sketchfab.com/3d-models/light-commercial-truck-07-low-poly-model-3be03b6a43aa41898c9ca806b8787052
  Generic sedan 2010 - Low poly model
    https://sketchfab.com/3d-models/generic-sedan-2010-low-poly-model-7fd6e15785fa4aa9bfd6e31eb7c97ba6
  Modern Hatchback - Low Poly model
    https://sketchfab.com/3d-models/modern-hatchback-low-poly-model-055ff8a21b8d4d279debca089e2fafcd
  '80s Generic USA Station wagon - Low poly model
    https://sketchfab.com/3d-models/80s-generic-usa-station-wagon-low-poly-model-aa0becb6e854422596cac6b21bf79787
  80s Generic midsize sedan - Low poly model
    https://sketchfab.com/3d-models/80s-generic-midsize-sedan-low-poly-model-e2678da920cc4be68dbc193727919ffb
  80 American Sedan - Low poly model
    https://sketchfab.com/3d-models/80-american-sedan-low-poly-model-892b2684fb37442299bfad9222cf331c

Trees, props and surfaces from Poly Haven (https://polyhaven.com), CC0.
Leaves from ambientCG (https://ambientcg.com), CC0.

Three.js (c) 2010-2023 three.js authors, MIT License.
meshoptimizer (c) 2016-2022 Arseny Kapoulkine, MIT License.

No car manufacturer or asset author is affiliated with or endorses this game.
```

## Known issues

1. **The player sedan still has the shape of a real car.** Removing a manufacturer's badge does not settle design-right or trademark questions about a real car's shape. CC BY 4.0 covers only the rights the model's author can license, and says that patent and trademark rights are not licensed. The game's own name for the car does not change this. Get legal advice or use an original design before a commercial release. The traffic cars' author describes some models as inspired by real cars, so the same question applies there, less directly.
2. **Emblem in the car's texture: removed.** A three-pointed star in the `plastic` roughness image is now painted over by `tools/bake_sedan.mjs`; `sedan.glb` was rebuilt on 29 December 2026. The original in `assets/raw/` still has it.
3. **Credits are in the game.** Main menu, Credits (`cred` in `src/92_ui.js`): authors, source links, licence link and the note that changes were made. Keep it in step with this file.
4. **The box truck is no longer found on Sketchfab.** Its licence is proved only by the details embedded in the downloaded file. CC BY 4.0 is irrevocable for copies already obtained, but keep that source file as evidence.
5. **Earlier origins are taken on trust.** The licence claims come from the uploaders. Where Peter_D's and Daniel Zhabotinsky's meshes and textures originally came from could not be proved. The traffic textures include what look like photographs of car parts.
6. **`traffic.webp` contains unused number-plate artwork** with joke registrations and some game or car references. No geometry uses those tiles, so they can be blanked.
7. **Bake scripts** for `gt.glb` and the surfaces are in `tools/bake_src/`. The downloaded originals of most Poly Haven and ambientCG files are not kept here; they can be fetched again from the links above.
8. **Do not publish the whole folder as it stands.** `assets/raw/`, `_cand/` and `_glb` hold original models, some with manufacturer names, badges or logos. The parent `.gitignore` excludes them from git, but a plain copy or upload would include them.

No shipped file is without a recorded source, and no licence above forbids public redistribution.

## Downloaded but not shipped in `assets/`

- **Cars, all CC BY 4.0 (embedded):** 1992 Smaland 150 Sedan (Andrew Duong), Volvo 240 styled sedan car (Libau Media), Muscle Car Concept (ViktorKom), Gourami - Luxury Saloon (Fishboe), British van (Daniel Zhabotinsky). The first four have copies in `_cand/`.
- **Poly Haven models, CC0:** island_tree_02, shrub_04, street_lamp_01, modular_fire_escape, modular_urban_apartments_facade.
- **ambientCG, CC0:** LeafSet010 (read by the script but not used in the result), LeafSet027, Foliage001.
- **Poly Haven skies, CC0:** kloofendal_48d_partly_cloudy_puresky, kloppenheim_06_puresky, overcast_soil_puresky. These are in `studio/`, used by the vehicle viewer and not by the game. They ship only if `studio/` is published.

## Sky (added 29 December 2026)

| File | Source | Licence | Original | In the game | Memory on the GPU | Used |
|---|---|---|---|---|---|---|
| `assets/sky.webp` strips 0-1 (cumulus cover, brightness) | Poly Haven `kloofendal_48d_partly_cloudy_puresky`, Greg Zaal and Jarod Guest | CC0 | 8192 x 4096 HDR, 75 MB | 6144 x 768 each | whole picture 6144 x 3840, one 8-bit channel with mipmaps: about 31 MB (calculated); 1.0 MB to download | sky dome and car reflections, late morning to mid afternoon |
| strips 2-3 (high cloud cover, brightness) | Poly Haven `kloofendal_38d_partly_cloudy_puresky`, Greg Zaal and Jarod Guest | CC0 | 8192 x 4096 HDR, 77 MB | as above | as above | morning, evening, night |
| strip 4 (closed cloud deck) | Poly Haven `mud_road_puresky`, Sergey Rudavin and Jarod Guest | CC0 | 4096 x 2048 HDR, 16 MB | as above | as above | overcast, rain, fog |

Made by `tools/bake_sky.mjs`. The originals are not kept in the project. The photograph's own sun and sky colour are divided out; the game's sun and air light the clouds.

## Player cars using traffic models (29 December 2026)

| Player car | Model (Daniel Zhabotinsky, CC BY 4.0, already credited above) | Triangles | Scale |
|---|---|---|---|
| Marlowe Eight | sedan | 12,862 | 1 |
| Tarn 4x4 | suv | 17,721 | 1 |
| Kestrel R4 | hatch | 10,101 | 1 |
| Civita 1.5 | hatch | 10,101 | 1.031 |
| Stallion 5.0 | older | 15,198 | 0.975 |
| Drover 4x4 | pickup | 16,954 | 1 |

## Playable cars imported by `tools/bake_car.mjs`

All CC BY 4.0, obtained as GLB from the Objaverse dataset, which mirrors freely downloadable Sketchfab models with their licence. Attribution is also embedded in every `.glb` and shown on the in-game credits page.

**Limits of these licences.** CC BY covers the modeller's work. It says nothing about the design or trade marks of a real manufacturer. Most of these shapes are recognisably based on real cars; the game uses invented names and the maker's badges and wordmarks found were removed, but that does not settle design or trade mark questions. They need a rights review before any commercial release. Gourami and Afsona are original designs by their modellers.

| Car | Source | Author | Source tris | Drawn tris | LOD 1 / 2 | Files KB | Texture layers | Known limits |
|---|---|---|---|---|---|---|---|---|
| Afsona E1 (`afsona`) | [Afsona - Modern Electric Vehicle - Hyper Car](https://sketchfab.com/3d-models/afsona-modern-electric-vehicle-hyper-car-9fa46080fb204b3ba0c4de40255c57e1) | gbarzu | 577,698 | 91,339 | 8,885 / 1,181 | 677 | 0 x 0 | interior is simple |
| Aldren H4 (`aldrenh`) | [Mercedes-Benz A45 AMG 2018](https://sketchfab.com/3d-models/mercedes-benz-a45-amg-2018-9482f251f9c34a6e91d7777db5934cfc) | Lexyc16 | 447,156 | 86,149 | 9,816 / 1,302 | 947 | 0 x 0 | reduced at 1.1 mm error |
| Auriga V12 (`auriga`) | [2021 Lamborghini Countach LPI 800-4](https://sketchfab.com/3d-models/2021-lamborghini-countach-lpi-800-4-d76b94884432422b966d1a7f8815afb5) | Lexyc16 | 259,826 | 98,947 | 9,837 / 956 | 810 | 0 x 0 | rear tyre partly behind its skirt |
| Castellari Dodici (`dodici`) | [Ferrari Testarossa](https://sketchfab.com/3d-models/ferrari-testarossa-82b38bec977044be82822ce598abafc6) | Lexyc16 | 55,912 | 39,534 | 7,154 / 942 | 380 | 0 x 0 | opaque dark glass, no brakes modelled |
| Corvin E3 Sport (`corvin`) | [BMW M3 Coupe (E30) 1986](https://sketchfab.com/3d-models/bmw-m3-coupe-e30-1986-8fa21fe97a6042a2a09e0b09fd546b91) | Lexyc16 | 360,217 | 98,427 | 9,354 / 991 | 857 | 0 x 0 | stored normals rebuilt on bonnet, bumper and fenders |
| Fairway 24Z (`fairway`) | [Nissan Fairlady Z S30(240Z) 1978](https://sketchfab.com/3d-models/nissan-fairlady-z-s30240z-1978-0d9286ebb8cc426e993e1d398b874a34) | Lexyc16 | 196,634 | 96,129 | 9,408 / 1,000 | 1065 | 2 x 512 | raised 35 mm from the slammed source |
| Falke Turbo (`falke`) | [Porsche 911 (930) Turbo 1975](https://sketchfab.com/3d-models/porsche-911-930-turbo-1975-de1ffd344c41481892511f7fd332c136) | Lexyc16 | 61,218 | 50,179 | 6,767 / 947 | 437 | 0 x 0 | opaque dark glass, no interior |
| Gourami Saloon (`gourami`) | [Gourami - Luxury Saloon](https://sketchfab.com/3d-models/gourami-luxury-saloon-bf29aca039c447ab913608e3f6818875) | Fishboe | 107,768 | 79,271 | 9,488 / 1,018 | 649 | 0 x 0 | opaque dark glass |
| Halcyon Eleven (`halcyon`) | [2017 Aston Martin DB11 [5.2L Twin-Turbo V12]](https://sketchfab.com/3d-models/2017-aston-martin-db11-52l-twin-turbo-v12-936854ba7dde46f09a47d355d433808c) | Hari | 296,071 | 104,412 | 8,332 / 884 | 1636 | 3 x 512 | engine bay left out |
| Hoshi NS (`hoshi`) | [Honda NSX 1990](https://sketchfab.com/3d-models/honda-nsx-1990-1cc15628a00a4739a6b6c01128927c8d) | Lexyc16 | 100,362 | 51,222 | 6,317 / 965 | 468 | 1 x 512 | opaque dark glass, pop-up lamps closed |
| Raijin GT-4 (`raijin`) | [Nissan Skyline R34 GT-R](https://sketchfab.com/3d-models/nissan-skyline-r34-gt-r-ff8fb2251dfa4bb9979e7022c5a6666c) | Lexyc16 | 62,468 | 46,975 | 6,647 / 968 | 582 | 2 x 512 | opaque dark glass, no interior or brakes; lamp and badge textures at 512 px |
| Stag 428 (`stag`) | ['67 Mustang (High poly)](https://sketchfab.com/3d-models/67-mustang-high-poly-4223fcc87baa4ac58be2910a5367d7d0) | Nick Broad | 204,732 | 95,860 | 9,788 / 1,072 | 764 | 0 x 0 | front wheels moved in 74 mm each to sit under the arches |
| Warden 110 (`warden`) | [Land Rover Defender 110](https://sketchfab.com/3d-models/land-rover-defender-110-5773ec04488b46148816b5f7a9f3f44f) | meeww | 687,678 | 85,850 | 8,909 / 932 | 1154 | 0 x 0 | hub detail omitted; opaque where the source was |

Changes made to every one: scaled to the real length, badges and props left out, hidden faces removed, simplified under an absolute error limit, materials re-tagged for the game's car shader, wheels split off, several bodies raised 12 to 35 mm so that the tyres have room to move.

### The starter car: `civita.glb`, `civita_lod.glb`, `civita.webp` (added 30 December 2026)
Civita 1.5 is based on ["(FREE) 1995 Fiat Punto GT"](https://sketchfab.com/3d-models/free-1995-fiat-punto-gt-48db6facb4b64e99b60f36b8c01185e1) by Karol Miklas (lionsharp), CC BY 4.0, checked with Sketchfab on 30 December 2026. The author's note: free for use in projects, also commercial, credit welcome. 34,237 triangles in the source, 32,780 drawn, 845 KB.
Made by `tools/prep_civita.mjs`, then `tools/bake_car.mjs`: badges (925 triangles) and tire lettering removed, the yellow turned into a neutral layer that takes any paint, wheels straightened, body scaled to the 2.66 m wheelbase and wheels to the 0.32 m radius the car already drove on. Mass, tires, engine, springs, wheelbase, track and wheel radius are the old numbers; the crash box is 12 cm shorter at each end, to match the body.

### Licences looked up again on 30 December 2026
Every model above was obtained as CC BY 4.0 from the Objaverse copy, and its file says so. Sketchfab's own pages now show **CC BY-NonCommercial** for four of them, all by Lexyc16: Fairway 24Z, Corvin E3 Sport, Aldren H4 and Auriga V12. Three pages are gone (Castellari Dodici, Afsona, the light box truck). A Creative Commons licence cannot be withdrawn from a copy already received under it, but anyone who wants to sell this game should ask the author or replace those four first. The rest still read CC BY.

### Looked at and turned down

| Model | Reason |
|---|---|
| Pickup `2c2fcccd` | parts named after a redistribution site; the licence label cannot be trusted |
| BMW i8 `c8846667`, Range Rover Sport `1ecc16b3` | anonymous part names, no statement of authorship |
| Asian Aesthet Luxury SUV `a1fedd42` (ming_he, CC BY 4.0) | licence is fine; judged from its picture and parts list, it is a smooth design study with arches standing clear of the body, not a believable road car beside the others |
| Raptor `890b926a`, Diablo `ebbd0d5f` | part names follow a commercial game's file format |
| Uploads stating Assetto Corsa or similar as origin; David_Holiday uploads | taken from, or probably taken from, commercial games |
| `8367a42e` and similar concepts | cartoon proportions |
| Urus `32964087`, Land Explorer `343551d3`, `86d5ad6f`, Lotus `75e9045a` | broken textures, holes, no materials |

## The kit: `kit.glb`, `kit.json`, `kit_c.webp`, `kit_n.webp` (added 30 December 2026)
Tools, lamps, containers, shelves, a gas pump and a lift, baked together by `tools/bake_props.mjs` from the list in `tools/prop_table.mjs`: two levels of detail each, one set of pictures (8 pages, about 56 MB on the graphics chip), 5.4 MB to download. Poly Haven things are CC0. The pump and the lift are CC BY 4.0, checked with Sketchfab on 30 December 2026, credit required. The pump was recolored and its lettering and stickers painted over.

| Source | Author | Licence | In the kit (triangles near/far) |
|---|---|---|---|
| [metal_tool_chest](https://polyhaven.com/a/metal_tool_chest) | Poly Haven | CC0 | `chest` 3,596/488 |
| [metal_toolbox](https://polyhaven.com/a/metal_toolbox) | Poly Haven | CC0 | `toolbox` 2,196/297 |
| [tool_cart](https://polyhaven.com/a/tool_cart) | Poly Haven | CC0 | `cart` 4,195/570 |
| [steel_frame_shelves_02](https://polyhaven.com/a/steel_frame_shelves_02) | Poly Haven | CC0 | `shelfA` 1,498/210 |
| [worn_metal_rack](https://polyhaven.com/a/worn_metal_rack) | Poly Haven | CC0 | `shelfB` 1,606/236 |
| [steel_frame_shelves_03](https://polyhaven.com/a/steel_frame_shelves_03) | Poly Haven | CC0 | `shelfC` 2,399/334 |
| [old_tyre](https://polyhaven.com/a/old_tyre) | Poly Haven | CC0 | `tyre` 1,300/182 |
| [rusted_wheel_rim_01](https://polyhaven.com/a/rusted_wheel_rim_01) | Poly Haven | CC0 | `rim` 1,700/238 |
| [bench_vice_01](https://polyhaven.com/a/bench_vice_01) | Poly Haven | CC0 | `vise` 1,500/224 |
| [drill_press_01](https://polyhaven.com/a/drill_press_01) | Poly Haven | CC0 | `press` 4,597/641 |
| [portable_welding_cart](https://polyhaven.com/a/portable_welding_cart) | Poly Haven | CC0 | `welder` 4,173/587 |
| [old_military_compressor](https://polyhaven.com/a/old_military_compressor) | Poly Haven | CC0 | `compressor` 6,275/727 |
| [mounted_fluorescent_lights](https://polyhaven.com/a/mounted_fluorescent_lights) | Poly Haven | CC0 | `lampFluor` 854/125 |
| [desk_lamp_arm_01](https://polyhaven.com/a/desk_lamp_arm_01) | Poly Haven | CC0 | `lampArm` 2,464/264 |
| [caged_hanging_light](https://polyhaven.com/a/caged_hanging_light) | Poly Haven | CC0 | `lampCage` 1,849/263 |
| [industrial_pipe_lamp](https://polyhaven.com/a/industrial_pipe_lamp) | Poly Haven | CC0 | `lampPipe` 1,198/167 |
| [combination_wrench](https://polyhaven.com/a/combination_wrench) | Poly Haven | CC0 | `wrench` 420/60 |
| [adjustable_wrench](https://polyhaven.com/a/adjustable_wrench) | Poly Haven | CC0 | `wrenchA` 493/72 |
| [pipe_wrench](https://polyhaven.com/a/pipe_wrench) | Poly Haven | CC0 | `wrenchP` 699/98 |
| [ratchet_wrench](https://polyhaven.com/a/ratchet_wrench) | Poly Haven | CC0 | `ratchet` 499/70 |
| [pliers](https://polyhaven.com/a/pliers) | Poly Haven | CC0 | `pliers` 643/64 |
| [tongue_groove_pliers](https://polyhaven.com/a/tongue_groove_pliers) | Poly Haven | CC0 | `pliersT` 456/59 |
| [cross_pein_hammer](https://polyhaven.com/a/cross_pein_hammer) | Poly Haven | CC0 | `hammer` 420/60 |
| [screwdriver](https://polyhaven.com/a/screwdriver) | Poly Haven | CC0 | `driver` 300/60 |
| [screwdrivers_02](https://polyhaven.com/a/screwdrivers_02) | Poly Haven | CC0 | `drivers` 500/70 |
| [handsaw_wood](https://polyhaven.com/a/handsaw_wood) | Poly Haven | CC0 | `saw` 378/60 |
| [metal_jerrycan](https://polyhaven.com/a/metal_jerrycan) | Poly Haven | CC0 | `jerry` 1,498/209 |
| [plastic_jerrycan](https://polyhaven.com/a/plastic_jerrycan) | Poly Haven | CC0 | `jerryP` 1,000/140 |
| [oil_tin](https://polyhaven.com/a/oil_tin) | Poly Haven | CC0 | `oilTin` 619/86 |
| [small_oil_can_01](https://polyhaven.com/a/small_oil_can_01) | Poly Haven | CC0 | `oilCan` 1,480/181 |
| [multi_cleaner_5_litre](https://polyhaven.com/a/multi_cleaner_5_litre) | Poly Haven | CC0 | `jug` 620/86 |
| [all_purpose_cleaner](https://polyhaven.com/a/all_purpose_cleaner) | Poly Haven | CC0 | `cleaner` 620/84 |
| [cleaner_tin_01](https://polyhaven.com/a/cleaner_tin_01) | Poly Haven | CC0 | `tin` 480/66 |
| [lubricant_spray](https://polyhaven.com/a/lubricant_spray) | Poly Haven | CC0 | `lube` 553/59 |
| [spray_paint_bottles](https://polyhaven.com/a/spray_paint_bottles) | Poly Haven | CC0 | `spray` 449/62 |
| [cardboard_box_01](https://polyhaven.com/a/cardboard_box_01) | Poly Haven | CC0 | `carton` 900/126 |
| [wooden_crate_01](https://polyhaven.com/a/wooden_crate_01) | Poly Haven | CC0 | `crate` 1,100/152 |
| [plastic_container](https://polyhaven.com/a/plastic_container) | Poly Haven | CC0 | `tub` 800/112 |
| [wooden_bucket_01](https://polyhaven.com/a/wooden_bucket_01) | Poly Haven | CC0 | `bucket` 899/126 |
| [metal_stool_01](https://polyhaven.com/a/metal_stool_01) | Poly Haven | CC0 | `stoolM` 1,299/175 |
| [boombox](https://polyhaven.com/a/boombox) | Poly Haven | CC0 | `boombox` 1,896/266 |
| [wall_clock](https://polyhaven.com/a/wall_clock) | Poly Haven | CC0 | `clock` 900/123 |
| [vintage_radio_transceiver](https://polyhaven.com/a/vintage_radio_transceiver) | Poly Haven | CC0 | `radio` 2,479/363 |
| [retro_multimeter](https://polyhaven.com/a/retro_multimeter) | Poly Haven | CC0 | `meter` 1,229/139 |
| [clipboard](https://polyhaven.com/a/clipboard) | Poly Haven | CC0 | `clipboard` 606/64 |
| [metal_office_desk](https://polyhaven.com/a/metal_office_desk) | Poly Haven | CC0 | `desk` 2,199/307 |
| [wooden_ladder](https://polyhaven.com/a/wooden_ladder) | Poly Haven | CC0 | `ladder` 1,454/168 |
| [wooden_broom](https://polyhaven.com/a/wooden_broom) | Poly Haven | CC0 | `broom` 1,200/164 |
| [dustpan](https://polyhaven.com/a/dustpan) | Poly Haven | CC0 | `dustpan` 500/70 |
| [rusted_spade_01](https://polyhaven.com/a/rusted_spade_01) | Poly Haven | CC0 | `spade` 900/126 |
| [hand_truck](https://polyhaven.com/a/hand_truck) | Poly Haven | CC0 | `handtruck` 2,027/293 |
| [tire_pump](https://polyhaven.com/a/tire_pump) | Poly Haven | CC0 | `pump` 898/126 |
| [korean_fire_extinguisher_01](https://polyhaven.com/a/korean_fire_extinguisher_01) | Poly Haven | CC0 | `extinguisher` 1,499/209 |
| [rubber_boots](https://polyhaven.com/a/rubber_boots) | Poly Haven | CC0 | `boots` 1,300/182 |
| [metal_trash_can](https://polyhaven.com/a/metal_trash_can) | Poly Haven | CC0 | `trash` 1,698/238, `trashOld` 1,696/236 |
| [trashbag](https://polyhaven.com/a/trashbag) | Poly Haven | CC0 | `trashbag` 900/126 |
| [garden_hose_wall_mounted_01](https://polyhaven.com/a/garden_hose_wall_mounted_01) | Poly Haven | CC0 | `hose` 2,092/254 |
| [exterior_aircon_unit](https://polyhaven.com/a/exterior_aircon_unit) | Poly Haven | CC0 | `aircon` 1,790/249 |
| [power_box_01](https://polyhaven.com/a/power_box_01) | Poly Haven | CC0 | `meterBox` 1,725/251 |
| [utility_box_01](https://polyhaven.com/a/utility_box_01) | Poly Haven | CC0 | `utilA` 1,100/154 |
| [utility_box_02](https://polyhaven.com/a/utility_box_02) | Poly Haven | CC0 | `utilB` 1,300/181 |
| [propane_tank](https://polyhaven.com/a/propane_tank) | Poly Haven | CC0 | `propane` 966/126 |
| [wooden_picnic_table](https://polyhaven.com/a/wooden_picnic_table) | Poly Haven | CC0 | `picnic` 1,800/251 |
| [planter_box_01](https://polyhaven.com/a/planter_box_01) | Poly Haven | CC0 | `planter` 1,300/182 |
| [water_manhole_cover](https://polyhaven.com/a/water_manhole_cover) | Poly Haven | CC0 | `manhole` 304/70 |
| [security_light](https://polyhaven.com/a/security_light) | Poly Haven | CC0 | `security` 844/98 |
| [industrial_wall_sconce](https://polyhaven.com/a/industrial_wall_sconce) | Poly Haven | CC0 | `sconce` 1,394/196 |
| [gas pump](https://sketchfab.com/3d-models/gas-pump-add0f902b9164718bd0540e88bf9927e) | 打螺丝 | CC-BY-4.0 | `gasPump` 13,405/1,500 |
| [Car lift](https://sketchfab.com/3d-models/car-lift-1b4ae76820294373bc19ee16b9a4db61) | Sargone | CC-BY-4.0 | `liftPosts` 6,500/499, `liftArms` 4,466/399 |

## New engine sound banks

`eng_v6`, `eng_f6`, `eng_v12`, `eng_f12`: the same recorded combustion cycles as the other banks, laid out in each engine's firing order by `tools/audio/engine.py`. They are arrangements, not recordings of such engines. `eng_ev` is fully synthetic (whole-number motor and gear orders).

### Texture review of the imported cars (29 December 2026)

Every texture that ships with an imported car was looked at by eye. Two were taken out because the model's licence cannot be assumed to cover them:

- Hoshi NS: the lamp texture was a photograph of a real car with its maker's badges. The lamps now use plain lens colour.
- Fairway 24Z: the seat-belt texture was a product photograph with a maker's name. The belts are now plain.

Still shipped, origin not stated by the modeller: Fairway's lamp close-ups and Halcyon's lamp atlas. Neither shows a name or badge. Both should be replaced with our own if the game is ever released.
Earlier commits on the local `night-build` branch still contain the two removed pictures.

## Fonts
- `assets/fonts/Overpass.ttf`: Overpass, SIL Open Font License 1.1, from the Google Fonts repository (ofl/overpass). Interface text. Licence beside it.
- `assets/fonts/BarlowCondensed-Medium.ttf`, `-SemiBold.ttf`: Barlow Condensed, SIL Open Font License 1.1, from the Google Fonts repository (ofl/barlowcondensed). Instruments, figures and performance data. Licence beside it.
- `assets/fonts/ZillaSlab-SemiBold.ttf`: Zilla Slab SemiBold, SIL Open Font License 1.1, from the Google Fonts repository (ofl/zillaslab). Titles and names. Licence beside it.
