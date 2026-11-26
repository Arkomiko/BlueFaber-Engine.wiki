[Wiki home](https://github.com/Arkomiko/BlueFaber-Engine/wiki) · [Русский](https://github.com/Arkomiko/BlueFaber-Engine/wiki/Узловые-шаблоны)

BLUSTREE and BLUSMOR are planned examples of what a mod author could build on the canvas. Each package groups ordinary editable nodes and the resources they refer to. Opening the package should reveal how the parts connect and let the author change those connections.

### BLUSTREE · from a log to planks

The first slice connects a **log**, **planks** and the **recipe** that turns one into the other. This gives the template a small, visible test. Change the recipe, save the graph, reopen it and inspect the crafting result in the selected game version. The wider package covers leaves and saplings, wooden construction blocks, doors, tools and boats.

### BLUSMOR · from ore to ingot

The graph follows the material through three linked decisions.

| Part of the graph | Expected behavior |
| --- | --- |
| World generation and loot | Stone and, where the profile supports it, deepslate ore drop raw Blusmor when mined with a stone pickaxe or better. |
| Smelting | A furnace or blast furnace turns raw Blusmor into an ingot. |
| Storage | Nine raw items or nine ingots make their respective storage block. Each block unpacks back into the same nine items. |

The model, loot, mining requirements, recipes and localization all refer to resource identifiers. Renaming the package's namespace is a way to check that those connections survive across the graph. Planned extensions include armor, rails, mechanisms, vehicles, a trident and a lightning rod.

[Template design](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/TEMPLATES.md) · [BLUSMOR resource IDs and checks](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/BLUSMOR.md) · [Project map](https://github.com/Arkomiko/BlueFaber-Engine/wiki/Project-map)
