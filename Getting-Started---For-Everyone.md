# WARNING: This page is outdated. Some of the steps that it advises are no longer necessary.
# Welcome to Trimmed!
This system was primarily for the new armor trim system coming in 1.20, since there's not a good way for multiple different sources to add new overrides to a single model, but it can be used in many other ways as well. The following features exist within Trimmed:
- Item overrides: Trimmed lets you specify item overrides in a separate file in `models/item/overrides`. This lets multiple sources add item model overrides to any item model.
- Client-sided "tags": These are completely separate from vanilla's tags system. They are client-sided only, which means they don't exist on the server.
- Client-sided "maps": Maps are a new datapack element, adjacent to tags. These function by defining pairs of some element to another element. The key must be a resource location and the value must be a string. These will have a normal server-side/client-sided sync system similar to vanilla's tags, as well as a client-side only form like what is described above.

## Item Model Overrides
Item overrides are usually specified from inside the relevant model file, but this means that if anyone wants to add an override, they must completely overwrite the model file. This generally was a non-issue prior to armor trims, as you would generally only have one resource pack to change the models of stuff you wanted changed. However, now you may want multiple armor trim datapacks and each one overwrites the model file for the armor item models.



# Adding a Trim Material
For a finished example, see https://github.com/dhyces/trimmed/tree/1.19.4-ML/Packs/SeaweedMaterial.

## Quick Start

1. Create a trim material json in `data/<datapack-name>/trim_material/`. [Ref](https://github.com/dhyces/trimmed/blob/1.19.4-ML/Packs/SeaweedMaterial/data/seaweedmaterial/trim_material/kelp.json)
2. Add the item associated with your trim material to the `trim_materials` item tag, located in `data/minecraft/tags/items/trim_materials.json`. [Ref](https://github.com/dhyces/trimmed/tree/1.19.4-ML/Packs/SeaweedMaterial/data/minecraft/tags/items)
3. Create the texture palette for your material and place it in `assets/<resourcepack-name>/textures/trims/color_palettes/`. [Ref](https://github.com/dhyces/trimmed/blob/1.19.4-ML/Packs/SeaweedMaterial/assets/seaweedmaterial/textures/trims/color_palettes/kelp.png)
4. Create the lang entry for your trim material. Make sure the key matches what you have in your trim material json. [Ref](https://github.com/dhyces/trimmed/blob/1.19.4-ML/Packs/SeaweedMaterial/assets/seaweedmaterial/lang/en_us.json)
6. Create all of the models for the items you are targeting in `assets/<resourcepack-name>/models/item/`. [Ref](https://github.com/dhyces/trimmed/tree/1.19.4-ML/Packs/SeaweedMaterial/assets/seaweedmaterial/models/item)
5. Create all of the necessary item model overrides in `assets/minecraft/models/item/overrides/`. [Ref](https://github.com/dhyces/trimmed/tree/1.19.4-ML/Packs/SeaweedMaterial/assets/minecraft/models/item/overrides)
6. Add your trim material to the client-map `assets/trimmed/maps/unchecked/custom_trim_material_permutations.json`. [Ref](https://github.com/dhyces/trimmed/blob/1.19.4-ML/Packs/SeaweedMaterial/assets/trimmed/maps/unchecked/custom_trim_material_permutations.json)

![Example 2](https://github.com/dhyces/trimmed/wiki/resources/example_2.png "Examples of custom armor trim models being used in game without overriding the model files")

# Adding a Trim Pattern
For a finished example, see https://github.com/dhyces/trimmed/tree/1.19.4-ML/Packs/ChunkedPattern

## Quick Start

1. Create a trim pattern json in `data/<datapack-name>/trim_pattern/`
2. Add the item associated with your trim pattern to the `trim_templates` item tag in `data/minecraft/tags/items/trim_templates.json`
3. Create a `minecraft:smithing_trim` recipe in `data/<datapack-name>/recipes/`
4. Add two pattern textures in `assets/<resourcepack-name>/trims/models/armor/`
5. Add your trim pattern's texture locations to the client-tag `assets/trimmed/tags/unchecked/custom_trim_pattern_textures.json`

![Example 3](https://github.com/dhyces/trimmed/wiki/resources/example_3.png "Example of custom armor trim patterns being used in game without overriding each other")