## Textures
### TextureInfoC
```
struct TextureInfoC {
    zero00: u32,
    zero04: u32,
    texture: [u8; 20],
    used: u32,
    unk36: i32, 
}
```
Contains one less entry than MW3 equivalent, `index` is not present

`unk36` is always `FF (-1)`, likely an end-of-file flag seen often throughout the files

## Materials
### MaterialsInfoC
```
struct MaterialInfoC {
    array_size: i32,
    count: i32,
    index_max: i32,
    unknown: i32, 
}
```
unknown in MW3 always seems to be `FF (-1)`, whereas in Recoil it is always `count - 1`.


### MaterialC
```
struct MaterialC {
    unk00: u8,
    flags: u8, // Seems to be a bool rather than bitflag in Recoil
    rgb: u16,
    red: f32,
    green: f32,
    blue: f32,
    pointer: u32,
    unk20: f32,
    unk24: f32,
    unk28: f32,
    unk32: u32,
    cycle_ptr: u32,
}
```

## Meshes
### MeshInfo
```
struct MeshInfo {
    unk00: u32, // always 0 or 1 (bool)
    unk04: u32, // either 0, 2 or 3
    parent_count: u32, // 1 - 30
    polygon_count: u32, // 0 - 120
    vertex_count: u32, // 0 - 171
    normal_count: u32, // 0 - 40
    morph_count: u32, // 0 - 53
    light_count: u32, // 0 - 94 
    unk32: u32, // always 0
    unk36: u32, // always 0
    unk40: u32, // always 0
    unk44: u32, // always 0
    polygons_ptr: u32, // 0, 23612716 - 26459760, 42982596 - 43397340
    vertices_ptr: u32, // 0, 23613264 - 26459616, 42981904 - 44039192
    normals_ptr: u32, // 0, 24119728 - 26207616, 43113132
    lights_ptr: u32, // 0, 23827628 - 25148464, 42984884 - 43398132
    morphs_ptr: u32, // 0, 23946176 - 24981856, 43245480 - 43348992
    unk68: f32, // -281.5 to 3456.0
    unk72: f32, // -18.0079.. to 268.8522..
    unk76: f32, // -197.8252.. to 4224.0
    unk80: f32, // 8.131516293641283e-20, 0.00551.. to 3677.1718..
    MeshOffset: u32
}
```

All the values of `m1\gamez.zbd` from Recoil. Named assuming same count and pointer order in MW3 and Recoil.
>The most important piece of information is the polygon count. If this is zero (0), then the vertex count, normal count, and morph count will all be zero

This also holds true.
Also, the switched `morph_count` and `morphs_ptr` order (or `light_count`, `lights_ptr`) is present as well:

`(8, 12, 0, 0, 1) (25137632, 25139824, 0, 25137984, 0)`

### PolygonInfo
`PolygonInfo` starts at `BAD4C` and is `1C` bytes long. (`m1\gamez.zbd`)