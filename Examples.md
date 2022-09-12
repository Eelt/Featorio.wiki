
# Additions

## Add Gold ore to every biome, at every y-level, with correct blockstate targets

Path: `./.minecraft/config/featorio/additions/gold_ore.json`

### JSON:
```
{
  "addition_type": "ore",
  "biome_spawns": {
    "whitelisted_biome_keys": "",
    "blacklisted_biome_keys": ""
  },
  "blockstates": [
    ["forge:ore_bearing_ground/netherrack","minecraft:nether_gold_ore"],
    ["minecraft:stone_ore_replaceables","minecraft:gold_ore"],
    ["minecraft:deepslate_ore_replaceables","minecraft:deepslate_gold_ore"]
  ],
  "configuration": {
    "triangular_placement": false,
    "size": 4,
    "count": 12,
    "bottom_anchor": -64,
    "top_anchor": 320,
    "rarity": 0,
    "discard": 0
  },
  "generation_step": "underground_ores"
}
```

## Add stony water lakes
Add water lakes to every biome, using `minecraft:stone` as the perimeter of the lake.

Path: `./.minecraft/config/featorio/additions/stony_water_lakes.json`
### JSON:
```
{
  "addition_type": "lake",
  "biome_spawns": {
    "whitelisted_biome_keys": "",
    "blacklisted_biome_keys": ""
  },
  "blockstates": {
    "fluid": "minecraft:water",
    "perimeter": "minecraft:stone"
  },
  "generate_perimeter": true,
  "configuration": {
    "triangular_placement": false,
    "size": 4,
    "count": 1,
    "bottom_anchor": -64,
    "top_anchor": 320,
    "rarity": 2,
    "discard": 0
  },
  "generation_step": "lakes"
}
```

# Modifications

## Modifying existing Desert Wells
Make existing Desert wells way more common: 

Path: `./.minecraft/config/featorio/modify/desert_well_modification.json`
### JSON:
```
{
  "modification_type": "placement",
  "feature_to_modify": "minecraft:desert_well",
  "biome_spawns": {
    "whitelisted_biome_keys": "forge:is_sandy",
    "blacklisted_biome_keys": ""
  },
  "configuration": {
    "triangular_placement": false,
    "size": 1,
    "count": 2,
    "bottom_anchor": 63,
    "top_anchor": 144,
    "rarity": 0,
    "discard": 0
  },
  "generation_step": "surface_structures"
}
```
# Removeals
## Remove Ice Spike placements

Path: `./.minecraft/config/featorio/removals/ice_spikes_removal.json`

### JSON:
```
{
  "removal_type": "placement",
  "feature_to_remove": "minecraft:ice_spike"
}
```