# Receitas — Create Fly: Renewable Recipes

Tabela completa das **20 receitas** implementadas em `src/main/resources/data/renewable_recipes/recipe/` para revisão de balanceamento.

> **Unidades de fluido (droplets do Fabric)**
> - `81000` droplets = **1 balde** (1000 mB)
> - `27000` droplets = **1/3 de balde** / 1 garrafa (≈ 333 mB)
> - `20250` droplets = **1/4 de balde** (250 mB)
> - `13500` droplets = **1/6 de balde** (≈ 167 mB)

## Tabela de receitas

| # | Tipo | Arquivo | Entradas (itens + fluido + calor/tempo) | Saída e quantidades |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `create:compacting` | `compacting/coal_from_charcoal.json` | 2x `minecraft:charcoal` · `heated` | 1x `minecraft:coal` |
| 2 | `create:compacting` | `compacting/calcite_from_bone_meal.json` | 4x `minecraft:bone_meal` + 1x `minecraft:cobblestone` + `13500` `minecraft:water` | 1x `minecraft:calcite` |
| 3 | `create:compacting` | `compacting/dripstone_block_from_mud.json` | 2x `minecraft:mud` + 1x `minecraft:calcite` | 2x `minecraft:dripstone_block` |
| 4 | `create:compacting` | `compacting/tuff_from_andesite.json` | 2x `minecraft:cobblestone` + 1x `minecraft:andesite` + `20250` `minecraft:lava` · `heated` | 2x `minecraft:tuff` |
| 5 | `create:compacting` | `compacting/diamond_from_coal_blocks.json` | 8x `minecraft:coal_block` + `27000` `minecraft:lava` · `superheated` | 1x `minecraft:diamond` |
| 6 | `create:compacting` | `compacting/deepslate_from_cobblestone.json` | 2x `minecraft:cobblestone` + 1x `minecraft:charcoal` + `13500` `minecraft:lava` · `heated` | 2x `minecraft:deepslate` |
| 7 | `create:mixing` | `mixing/limestone_from_calcite.json` | 2x `minecraft:calcite` + 1x `minecraft:sand` + `20250` `minecraft:water` | 2x `create:limestone` |
| 8 | `create:mixing` | `mixing/sulfur_from_tuff.json` | 2x `minecraft:tuff` + 1x `minecraft:netherrack` + `20250` `minecraft:lava` · `heated` | 2x `minecraft:sulfur` |
| 9 | `create:mixing` | `mixing/gunpowder_from_sulfur_spike.json` | 1x `minecraft:sulfur_spike` + 2x `minecraft:charcoal` + 1x `minecraft:bone_meal` · `heated` | 4x `minecraft:gunpowder` |
| 10 | `create:mixing` | `mixing/quartz_from_soul_sand.json` | 2x `minecraft:sand` + 1x `minecraft:soul_sand` + `20250` `minecraft:lava` · `heated` | 2x `minecraft:quartz` |
| 11 | `create:mixing` | `mixing/redstone_from_copper_nuggets.json` | 2x `minecraft:copper_nugget` + 1x `minecraft:redstone` + 1x `create:cinder_flour` + `13500` `minecraft:lava` · `heated` | 3x `minecraft:redstone` |
| 12 | `create:mixing` | `mixing/bone_meal_from_moss.json` | 2x `minecraft:moss_block` + 1x `minecraft:calcite` + `20250` `minecraft:water` | 4x `minecraft:bone_meal` |
| 13 | `create:mixing` | `mixing/dirt_from_compost.json` | 1x `minecraft:gravel` + 1x `minecraft:sand` + 2x `minecraft:bone_meal` + `13500` `minecraft:water` | 2x `minecraft:dirt` |
| 14 | `create:crushing` | `crushing/pointed_dripstone_from_block.json` | 1x `minecraft:dripstone_block` · `200 ticks` | 2x `minecraft:pointed_dripstone` + 75% 1x `minecraft:pointed_dripstone` + 25% 1x `minecraft:clay_ball` |
| 15 | `create:crushing` | `crushing/sulfur_spike_from_sulfur.json` | 1x `minecraft:sulfur` · `200 ticks` | 2x `minecraft:sulfur_spike` + 50% 1x `minecraft:sulfur_spike` + 25% 1x `minecraft:gunpowder` |
| 16 | `create:crushing` | `crushing/honeycomb_from_block.json` | 1x `minecraft:honeycomb_block` · `150 ticks` | 3x `minecraft:honeycomb` + 50% 1x `minecraft:honeycomb` |
| 17 | `create:milling` | `milling/clay_balls_from_mud.json` | 1x `minecraft:mud` · `100 ticks` | 2x `minecraft:clay_ball` + 50% 1x `minecraft:clay_ball` |
| 18 | `create:milling` | `milling/sand_from_flint.json` | 1x `minecraft:flint` · `100 ticks` | 1x `minecraft:sand` + 25% 1x `minecraft:clay_ball` |
| 19 | `create:filling` | `filling/magma_block_from_netherrack.json` | 1x `minecraft:netherrack` + `20250` `minecraft:lava` | 1x `minecraft:magma_block` |
| 20 | `minecraft:blasting` | `blasting/terracotta_from_packed_mud.json` | 1x `minecraft:packed_mud` · `100 ticks`, `0.15 xp` | 1x `minecraft:terracotta` |
