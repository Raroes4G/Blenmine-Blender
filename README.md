# The Blender of Blenmine

English · [Français](README.fr.md)

<img src="logo-400.png" width="120" alt="Blenmine">

A modified version of Blender 5.4, free and open source, that draws inside the window of Minecraft. The mod **[Blenmine](https://github.com/Raroes4G/Blenmine)** needs it; the ordinary
Blender does not work there, because it cannot do that.

*It is made by the authors of Blenmine. It is neither published nor approved by the Blender Foundation, Mojang or Microsoft. "Blender" is a
registered trademark of the Blender Foundation. Blender © Blender Authors, https://www.blender.org*

## Install

For 64-bit Windows, with the jar of Blenmine that comes from CurseForge. The *complete* jar already contains this program: with it, there is nothing to do here.

1. Download [`blenmine-blender-5.4-826d2d1bfbdd-windows-x64.zip`](https://github.com/Raroes4G/Blenmine-Blender/releases/download/v0.13.0-beta.1/blenmine-blender-5.4-826d2d1bfbdd-windows-x64.zip) (277 MB).
2. Extract it in `%USERPROFILE%\.blendermine\runtimes`. In the game, **F8** then *Open the folder* opens it.
3. Come back to the game: it opens Blender by itself (if not, press **F8**, then **It is there**). Do not start the program yourself.

It takes 740 MB. It is not signed, so Windows or an antivirus may warn you; `SHA256SUMS.txt` lets you check the download. A Blender you
already have is not changed. To remove this one, delete its folder.

## What was changed

- Minecraft is a platform for Blender, as Windows, macOS and Linux are: its windows are drawn in the game, which sends it the mouse and the keyboard.
- The MC Viewport, a second 3D view with the world of Minecraft in it.
- A few settings of the drawing: lighter shadows in that view, the world of Minecraft hidden in the others.

About 2500 lines were added in files of their own, and about a hundred in six files of Blender. They are in the folder `blenmine-source` of the archive.

## Sources

Blender is under the GNU GPL, version 3 or later, and so is this version. Each release has, next to the program:

- `blender-1af71923b26-source.zip`: the sources of Blender, commit `1af71923b265946ea69f15f9f71701935d40e8a3` of https://projects.blender.org/blender/blender, unchanged, without the data of its tests;
- `blenmine-source` in the archive of the program: what is changed in it, and the script that builds it.

Its libraries are at https://projects.blender.org/blender/lib-windows_x64 (commit `877c39f494ea17402a1d9ce8cc078bddb754cc74`). Their notices are in the folder `license` of the program.
