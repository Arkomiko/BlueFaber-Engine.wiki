[Wiki home](https://github.com/Arkomiko/BlueFaber-Engine/wiki) · [Русский](https://github.com/Arkomiko/BlueFaber-Engine/wiki/Восстановление-из-JAR)

A compiled mod can contain several kinds of evidence for one mechanic. A recipe may live in a resource file, a registration in a Java class, and a change to Minecraft behavior in a Mixin. The import design keeps the original archive available so that every recovered element can point to its origin.

| Evidence | How the proposed importer uses it |
| --- | --- |
| Archive entries, metadata and nested libraries | Record hashes, identify resources and infer the source profile and its dependencies. |
| Class files and verified matching sources | Index symbols with ASM. Use matching sources where available, or reconstruct Java with Vineflower and compare uncertain results with CFR. |
| Configuration, refmap and bytecode for a Mixin | Resolve the target method and injection point. A changed descriptor, a missing target and several matching injection points need different explanations. |
| Recognized operations and unresolved fragments | Give editable nodes a path back to the source. Keep the original bytes or resources and record why a fragment still needs attention. |

### Following one change

For the first recipe test, a reader should be able to move from the graph node to the original recipe entry, inspect the edited output and compare it in the target game. Checking Java recovery requires rebuilding against the recorded classpath, then comparing the public interface and observable behavior. Compiled classes can omit source names, comments and build configuration, so a readable listing alone cannot establish the original project layout.

[Recovery specification](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/JAVA-RECOVERY.md) · [Architecture](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/ARCHITECTURE.md) · [Component research](https://github.com/Arkomiko/BlueFaber-Engine/blob/main/docs/en-US/RESEARCH.md)
