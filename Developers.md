# Developers

## Supply weights for your mod

Bundle weight definitions with your mod's data resources. Use the same paths and fields as a [weight datapack](Weight-datapacks), with your items' namespace. Pack makers can override those definitions with their own datapacks.

Give raw materials and items with unusual recipes explicit weights. For ordinary crafting outputs, check the inferred results before adding fixed values for every item.

## Check an integration

The [compatibility guide](Mod-compatibility) covers containers, equipment, and movement. Test on both loaders if your mod supports both, and include a dedicated server with a separate client when your feature affects gameplay.

## Work on Heavy Inventories

See [contributing](Contributing) for the development setup, build, tests, translations, and reporting a reproducible issue.
