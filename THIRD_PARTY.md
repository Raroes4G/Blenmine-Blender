# Licenses and third-party components

English · [Français](THIRD_PARTY.fr.md)

## What belongs to Blenmine

| Folder | License |
|---|---|
| `mod/` (Java, shaders, texts) | GPL-3.0-or-later, with the additional permission to link with Minecraft and mod loaders written at the top of `LICENSE` |
| `blender/addon/` (Python, uses `bpy`) | GPL-3.0-or-later |
| `blender/ghost/`, `blender/patches/` (derived from GHOST, a part of Blender) | GPL-2.0-or-later, © Blender Authors for the original code |

## Blender

Blenmine uses Blender 5.4.0 Alpha (commit `1af71923b26`), © Blender Authors, https://www.blender.org. The program
`runtime/blendermine-blender.exe` is Blender, plus the files of `blender/ghost/` and the patches of `blender/patches/`.
Taken as a whole, it is under **GPL-3.0-or-later**.

Blender contains many libraries under various licenses (Apache 2.0, BSD, MIT, LGPL, MPL, Zlib…) and fonts.
Their notices are in `runtime/license/` (`license.md`, `licenses.json`, `others/`, `spdx/`): this folder must
go with every copy of the program.

"Blender" and its logo are trademarks of the Blender Foundation. The GPL covers the code, not the trademark. Blenmine
is neither published nor approved by the Blender Foundation. **Before publishing under this name, read their trademark rules.**

## Minecraft, Fabric

Nothing of Minecraft is included in the mod: no code, no texture. Minecraft belongs to Mojang AB and Microsoft, and its
license agreement applies to the mod. Fabric Loader and Fabric API are under Apache 2.0; they are required, not included.

The objects imported by `/blenmine import` contain textures of the game or of the active pack: the resulting `.blend`
cannot be redistributed without taking their rights into account.

## The complete `.jar` and the exported mods

- The complete `.jar` contains the adapted Blender. It carries `license/` (the notices of Blender and its libraries),
  `blendermine/source/` (all that Blenmine changes in Blender, and the script that builds it), `LICENSE` and this file. The
  sources of Blender itself are at the commit given above: https://projects.blender.org/blender/blender, with its libraries at
  https://projects.blender.org/blender/lib-windows_x64 (commit `877c39f494ea`). Each release comes with two archives of sources, that of
  Blenmine and that of Blender; `docs/BUILDING.md` says how to build all of it. The only other change is the name of the folder of whoever
  built the program, replaced in its paths. **Before publishing it**, read the trademark rules of the Blender Foundation.
- An exported mod contains Blenmine (GPL-3.0-or-later, with its license) and your scene. The scene is yours; if it shows
  textures of the game or of a pack, their rights apply.
- If the scene has scripts, the exported mod also contains Python (python.exe, its libraries and its standard library, reduced), taken from the installed Blender: license
  PSF-2.0 (`Python-2.0`), whose text is in `python-windows-x64.zip`. With it come *libffi* (MIT) and the *Visual C++ Runtime* of Microsoft (`vcruntime140*.dll`), which Blender
  distributes in the same way: its terms are those of Microsoft.

## What you may distribute

- **The mod (`.jar`)**: yes, under GPL-3.0-or-later, with its sources. It contains `LICENSE` and this file.
- **The adapted Blender (`runtime/`)**: under the GPL, provided you supply the complete corresponding sources (the commit
  of Blender above, its libraries, `blender/` of this project and the build scripts), and all the notices.
  As it is, `runtime/` **is not an archive ready to publish**: it points to your local build through
  junctions and hard links. Some optional components of the makers of graphics cards have their own
  terms: check `license.md` before publishing anything.

This file describes the licenses as we understand them; it is not legal advice.
