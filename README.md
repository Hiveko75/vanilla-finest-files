# Modpack Files

Unmodified copies of mods used by the [Vanilla Finest](https://modrinth.com/modpack/vanilla-finest-survival)
modpacks that are not on Modrinth. Modrinth modpacks may only download files from Modrinth, GitHub or
GitLab, so these files are kept here instead of inside each modpack. The packs link each file at a
fixed commit (raw.githubusercontent.com), and the Modrinth App downloads it when a pack is installed.

The files are the authors' own builds, not changed in any way. Each one stays under its author's
licence (each Traveler's Titles and Iris & Oculus Additions jar also contains its own licence file). When a mod becomes available on Modrinth, the packs switch to it and its copy here is no
longer needed.

| Mod | Author | Licence | Source | Files here |
|---|---|---|---|---|
| Touch'n Motion 1.0.5 (Fabric: 26.3, 26.2, 26.1.2, 1.21.11, 1.21.1) | STRadaT | GPL-3.0 ([text](LICENSES/GPL-3.0.txt)) | [victorkozhokin/emf-compat](https://github.com/victorkozhokin/emf-compat/tree/main/extensions/touch_n_motion), linked from its [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/touch-and-motion) | [mods/touch-n-motion/1.0.5](mods/touch-n-motion/1.0.5) |
| Traveler's Titles 1.0.0 (Fabric: 26.4, 26.3, 26.2, 26.1, 1.21.11) | Astryxion | LGPL-3.0 ([text](LICENSES/LGPL-3.0.txt), with [GPL-3.0](LICENSES/GPL-3.0.txt)) | [astryxion/Travelers-Titles](https://github.com/astryxion/Travelers-Titles) | [mods/travelers-titles/1.0.0](mods/travelers-titles/1.0.0) |
| Iris & Oculus Additions 1.7.1 (Fabric: 26.4.1, 26.2, 26.1.2, 1.21.11, 1.21.1) and 1.4.0 (Fabric: 26.3) | SpacEagle17 | AGPL-3.0 ([text](LICENSES/AGPL-3.0.txt)) | [SpacEagle17/IrisAdditions](https://github.com/SpacEagle17/IrisAdditions), downloaded from its [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/iris-additions) | [mods/iris-additions/1.7.1](mods/iris-additions/1.7.1), [mods/iris-additions/1.4.0](mods/iris-additions/1.4.0) |

Astryxion's Traveler's Titles is based on the original mod by YUNGNICKYOUNG
([YUNG-GANG/Travelers-Titles](https://github.com/YUNG-GANG/Travelers-Titles), LGPL-3.0). Each of its jars also contains
the [Reflections](https://github.com/ronmamo/reflections) 0.10.2 library by ronmamo (WTFPL and Apache-2.0).

Each Iris & Oculus Additions jar also contains the [MixinExtras](https://github.com/LlamaLad7/MixinExtras) 0.5.5 library by
LlamaLad7 (MIT) and the licence texts of Iris.

## Edition page

[docs/editions.html](docs/editions.html): a web page that explains the editions of Vanilla Finest and what "Standard save
file, will load in vanilla Minecraft" means. It is online at
<https://hiveko75.github.io/modpack-files/editions.html>. The texts are in [docs/lang](docs/lang), one file per language, and
the English text is also in the page itself: change both.

## AI disclosure

[AI-DISCLOSURE.md](AI-DISCLOSURE.md): how Hiveko uses AI in his mods, resource packs and modpacks. It applies to all of
his projects, not only Vanilla Finest.

## Preview pictures

[previews/26.3/previews.zip](previews/26.3/previews.zip): the pictures on the Look page of Modpack Setup's setup
screen, one for every resource pack style and shader (1280×720 JPEGs and `previews.json`, which says which picture
belongs to which style and shader). Made by Hiveko in Minecraft 26.3 with the pack's own resource packs and shaders,
using Helper Preview Maker. Every pack version uses the same pictures; the packs download the zip at a fixed commit.

If you are the author of one of these mods and would rather it was not hosted here, please open an
issue and it will be removed. Files already linked by a released pack version stay reachable at
their commit until then.
