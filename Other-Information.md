# Issues
You can report issues with this mod in the [issues tab](https://github.com/InterurbanDev/MinecraftRailroadBlocks/issues) above. You can also start a [discussion on GitHub](https://github.com/InterurbanDev/MinecraftRailroadBlocks/discussions) or contact us on [Bluesky](https://bsky.app/profile/interurban.dev).

# Dependencies
| Version | Architectury | Fabric API |
| --- | --- | --- |
| >= v0.5.0 | ✅ | Fabric Only |
| <= v0.4.0 | ❌ | Fabric Only |
## Architectury API
The [Architectury API](https://github.com/architectury/architectury-api) is required for all versions after and including v0.5.0. However, older version do not require Architectury API.
## Fabric API
The [Fabric API](https://github.com/FabricMC/fabric) is required for all Fabric versions of this mod.

# Languages
Minecraft Railroad Blocks supports the following languages:
| Language | Support Type | Versions | Percentage Translated |
| --- | --- | --- | --- |
| American English | ✅ | ✅ | 100% |
| British English | ✅ | ✅ | 100% |
| Simplified Chinese | Community | v0.3.2+ | 81% |

[![Help me Translate](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/translate/generic-singular_vector.svg)](https://github.com/InterurbanDev/MinecraftRailroadBlocks/blob/main/CONTRIBUTING.md)

# Suggestions
If you have any suggestions you can submit them in the [ideas section](https://github.com/InterurbanDev/MinecraftRailroadBlocks/discussions/categories/ideas) of the discussions page.

# Frequently Asked Questions (FAQ)
**Will you add version support for Minecraft 1.X.X?**

We have not decided which versions will be supported and which will not. If you want us to consider a specific version, please consider creating an issue/discussion for it on the Github page.
That being said here's some things to consider:
* We will not consider support for any version prior to Minecraft 1.0 (Alpha and Beta versions)
* We will not currently consider support for any snapshots (this may change in the future).
* Versions prior to 1.14 will never receive Fabric support.
* The older the Minecraft version is, the more difficult and less likely we are to support it.
* The main reason to support older versions is compatibility with other mods. Versions with more mods available are more likely to be considered.
* Older versions of Minecraft may not support features this mod implements.

***

**Will you create your own track system (like Create or Immersive Railroading)?**

This is not planned. I simply do not have the skill or knowledge required to create that kind of system. This mod will feature primarily decorative blocks, although some interactive blocks are planned for development.

***

**Why is the Architectury API required now?**

The simple answer is it makes it easier for me to develop this mod. Basically, Architectury allows me to develop one version of the mod and release it on several mod loaders. This isn't perfect, and there may be times where an issue is only present on one mod loader or I am unable to release a version for one mod loader. However, it is a lot easier than having several different versions of the mod developed independently.

# Differences between Mod Loaders
## Versions after v0.4.0
For versions after v0.4.0, there are few differences between the two mod loaders, and they are updated at the same time.
## Versions before v0.4.0
For older versions of the mod, version numbers between mod loaders varied as they were developed independently. This repository contains the old Forge versions of this mod. The old Fabric repository is located [here](https://github.com/InterurbanDev/MinecraftRailroadBlocksFabric).