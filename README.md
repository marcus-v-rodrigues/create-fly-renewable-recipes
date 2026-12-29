# Create Fly: Renewable Recipes

A **data-only** Fabric mod (no Java code) that adds balanced, renewable automation recipes for **Create Fly**.

## What it does

Adds recipes under the `renewable_recipes` namespace (`data/renewable_recipes/recipe/`) to make useful resources renewable and automatable using Create Fly machines (`compacting`, `mixing`, `crushing`, `milling`, `filling`) and the blast furnace (`blasting`).

See [RECIPES.md](RECIPES.md) for the full list of recipes, ingredients, fluids, and outputs.

## Requirements

- **Minecraft**: `26.4.1` (`~26.4.1`)
- **Fabric Loader**: `>=0.20.1`
- **Fabric API**: `0.170.1+26.4.1` (or compatible with `26.4.1`) — required to load `data/` from data-only Fabric mods
- **Java**: `>=25`
- **Create Fly**: `modid: create`, version `>=6.0.9-` (e.g., `6.0.9-3`)

> **Compatibility note**: At this time, there is no official Create Fly release for Minecraft `26.4.1` published on Modrinth or CurseForge (the latest official releases target `26.3`). During development, this mod is tested against a local build from the `port/26.4.1` branch of `Create-Fly`.

## Recipe format (Create Fly 6.0.9)

Recipes are JSON resources in `src/main/resources/data/renewable_recipes/recipe/`. The installed Create Fly port is version **6.0.9** (Minecraft 26.4.1); the schema below was checked against its source in `../create-fly/`.

- Use a recipe `type` such as `create:mixing`, `create:compacting`, `create:crushing`, `create:haunting` or `create:splashing`.
- Basin recipes (`mixing`, `compacting`) use the plural `ingredients` array, decoded by `SizedIngredient.LIST_CODEC`.
- Single-input processing recipes (`crushing`, `haunting`, `splashing`) use singular `ingredient`, decoded by `Ingredient.CODEC`.
- Item tags use the string form `"#namespace:tag"`, e.g. `"#minecraft:coals"` (not an object with a `tag` property).
- Outputs use `results`, as item IDs or objects with `id`, optional `count`, and optional `chance` (see `ProcessingOutput` in Create Fly for exact fields).
- Mixing recipes accept optional `processing_time` (default `100`), `fluid_ingredients`, `fluid_results`, and `heat_requirement`. Do not use camelCase `processingTime`.
- Use registry IDs valid for the target Minecraft/Create Fly build. Copper nuggets use `minecraft:copper_nugget` here. 

Example:

```json
{
  "type": "create:mixing",
  "ingredients": ["#minecraft:coals", "#minecraft:coals", "minecraft:blaze_powder"],
  "results": [{"id": "minecraft:gunpowder", "count": 3}]
}
```

Recipe types may have additional fields or constraints; consult their `MAP_CODEC` implementation in Create Fly before adding one. Validate the JSON and launch a server to catch registry/codec errors.

## Installation

1. Install **Fabric Loader** (`>=0.20.1`) for Minecraft `26.4.1` (client and/or server).
2. Place the compatible **Fabric API** and **Create Fly** jars in the `mods/` folder.
3. Place this mod's jar (`create-fly-renewable-recipes-26.4.1-<version>.jar`) in the `mods/` folder.
4. Launch the game or server.

Because this is a recipe mod with `"environment": "*"`, it works in both **singleplayer** and **dedicated servers**.

## Building locally

Requires JDK 25.

```bash
./gradlew build
```

The compiled `.jar` file is output to `build/libs/`.

## License

Licensed under the **MIT License**. See [LICENSE](LICENSE) for details.
