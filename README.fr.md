# Le Blender de Blenmine

[English](README.md) · Français

<img src="logo-400.png" width="120" alt="Blenmine">

Une version modifiée de Blender 5.4, libre et gratuite, qui s'affiche dans la fenêtre de Minecraft. Le mod **[Blenmine](https://github.com/Raroes4G/Blenmine)** en a besoin ; le Blender
ordinaire n'y marche pas, parce qu'il ne sait pas faire cela.

*Elle est faite par les auteurs de Blenmine. Elle n'est ni éditée ni approuvée par la Blender Foundation, Mojang ou Microsoft. « Blender » est une
marque déposée de la Blender Foundation. Blender © Blender Authors, https://www.blender.org*

## Installer

Pour Windows 64 bits, avec le jar de Blenmine qui vient de CurseForge. Le jar *complet* contient déjà ce programme : avec lui, il n'y a rien à faire ici.

1. Téléchargez [`blenmine-blender-5.4-826d2d1bfbdd-windows-x64.zip`](https://github.com/Raroes4G/Blenmine-Blender/releases/download/v0.13.0-beta.1/blenmine-blender-5.4-826d2d1bfbdd-windows-x64.zip) (277 Mo).
2. Extrayez-le dans `%USERPROFILE%\.blendermine\runtimes`. Dans le jeu, **F8** puis *Ouvrir le dossier* l'ouvre.
3. Revenez dans le jeu : il ouvre Blender tout seul (sinon, **F8** puis **Il y est**). Ne lancez pas le programme vous-même.

Il prend 740 Mo. Il n'est pas signé : Windows ou un antivirus peut donc vous avertir ; `SHA256SUMS.txt` permet de vérifier le téléchargement. Un
Blender que vous avez déjà n'est pas modifié. Pour enlever celui-ci, supprimez son dossier.

## Ce qui a changé

- Minecraft est une plateforme pour Blender, comme Windows, macOS et Linux : ses fenêtres sont dessinées dans le jeu, qui lui envoie la souris et le clavier.
- Le MC Viewport, une deuxième vue 3D avec le monde de Minecraft dedans.
- Quelques réglages du dessin : des ombres plus légères dans cette vue, le monde de Minecraft caché dans les autres.

Environ 2500 lignes ont été ajoutées dans des fichiers à part, et une centaine dans six fichiers de Blender. Elles sont dans le dossier `blenmine-source` de l'archive.

## Sources

Blender est sous licence GNU GPL, version 3 ou suivante, et cette version aussi. Chaque release contient, à côté du programme :

- `blender-1af71923b26-source.zip` : les sources de Blender, commit `1af71923b265946ea69f15f9f71701935d40e8a3` de https://projects.blender.org/blender/blender, sans modification et sans les données de ses tests ;
- `blenmine-source` dans l'archive du programme : ce qui y est changé, et le script qui le construit.

Ses bibliothèques sont sur https://projects.blender.org/blender/lib-windows_x64 (commit `877c39f494ea17402a1d9ce8cc078bddb754cc74`). Leurs notices sont dans le dossier `license` du programme.
