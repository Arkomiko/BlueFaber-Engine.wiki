[Wiki home](https://github.com/Arkomiko/BlueFaber-Engine/wiki) · [Русский](https://github.com/Arkomiko/BlueFaber-Engine/wiki/Перенос-проектов)

A port has a direction. Its source and target profiles each identify the game version, mod loader or server, Java version, mappings, dependencies and execution side. Changing any of those can change how the same operation behaves.

### One recipe, two runs

The first planned pair is **Fabric 1.21.1 and Fabric 1.21.4**. The input contains a crafting recipe and a model for the output item.

1. Build the input on 1.21.1 and record what crafting produces and what the item looks like.
2. Import the JAR. Follow the recipe node back to its resource, edit the result and build an independent 1.21.4 project.
3. Launch the target. Check the crafting result and display the item on a client. Both checks belong in the port report.
4. Start the reverse run from a JAR built independently on 1.21.4. A regenerated copy of the first input would only exercise choices already made on the way forward.

[First-port specification](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/PORTING-FIRST.md)

### When the platform changes

| Planned route | Question for the test |
| --- | --- |
| Upgrade or downgrade within a loader or server | Which identifiers, resource formats or behaviors changed between the two pinned versions? |
| Forge, NeoForge or Fabric to another loader on the same game version | Which registrations, events and dependencies have equivalents on the target? |
| Bukkit, Spigot or Paper to another server platform | Does the behavior rely on an extension specific to the source server? |
| Mod loader to server plugin, or the reverse | Which behavior can the target reproduce with the available client, server and registries? |

On Paper, the first boundary test pairs a recipe using vanilla items with an attempted custom registration. The expected report identifies which operation the server can express and where a capability is missing. A JAR that builds, a server that loads it and a recipe that works in-game are three distinct results.

[Route matrix](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/PORTING.md) · [Reading a JAR](https://github.com/Arkomiko/BlueFaber-Engine/wiki/Reading-a-JAR)
