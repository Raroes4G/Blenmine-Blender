# Licences et composants tiers

[English](THIRD_PARTY.md) · Français

## Ce qui appartient à Blenmine

| Dossier | Licence |
|---|---|
| `mod/` (Java, shaders, textes) | GPL-3.0-or-later, avec la permission additionnelle de liaison à Minecraft et aux chargeurs de mods écrite en tête de `LICENSE` |
| `blender/addon/` (Python, utilise `bpy`) | GPL-3.0-or-later |
| `blender/ghost/`, `blender/patches/` (dérivés de GHOST, une partie de Blender) | GPL-2.0-or-later, © Blender Authors pour le code d'origine |

## Blender

Blenmine utilise Blender 5.4.0 Alpha (commit `1af71923b26`), © Blender Authors, https://www.blender.org. Le programme
`runtime/blendermine-blender.exe` est Blender, plus les fichiers de `blender/ghost/` et le correctif de `blender/patches/`.
Pris dans son ensemble, il est sous **GPL-3.0-or-later**.

Blender contient de nombreuses bibliothèques aux licences variées (Apache 2.0, BSD, MIT, LGPL, MPL, Zlib…) et des polices.
Leurs notices sont dans `runtime/license/` (`license.md`, `licenses.json`, `others/`, `spdx/`) : ce dossier doit
accompagner toute copie du programme.

« Blender » et son logo sont des marques de la Blender Foundation. La GPL porte sur le code, pas sur la marque. Blenmine
n'est ni édité ni approuvé par la Blender Foundation. **Avant de publier sous ce nom, consultez leurs règles de marque.**

## Minecraft, Fabric

Rien de Minecraft n'est inclus dans le mod : ni code, ni texture. Minecraft appartient à Mojang AB et Microsoft, et son
contrat d'utilisation s'applique au mod. Fabric Loader et Fabric API sont sous Apache 2.0 ; ils sont requis, pas inclus.

Les objets importés par `/blenmine import` contiennent des textures du jeu ou du pack actif : le `.blend` obtenu ne
peut pas être redistribué sans tenir compte de leurs droits.

## Le `.jar` complet et les mods exportés

- Le `.jar` complet contient le Blender adapté. Il emporte `license/` (les notices de Blender et de ses bibliothèques),
  `blendermine/source/` (tout ce que Blenmine change dans Blender, et le script qui le construit), `LICENSE` et ce fichier. Les
  sources de Blender lui-même sont au commit indiqué plus haut : https://projects.blender.org/blender/blender, et ses bibliothèques à
  https://projects.blender.org/blender/lib-windows_x64 (commit `877c39f494ea`). Chaque version est accompagnée de deux archives de sources, celle
  de Blenmine et celle de Blender ; `docs/BUILDING.fr.md` dit comment construire le tout. Le seul autre changement est le nom du dossier de
  la personne qui a construit le programme, remplacé dans ses chemins. **Avant de le publier**, lisez les règles de marque de la Blender Foundation.
- Un mod exporté contient Blenmine (GPL-3.0-or-later, avec sa licence) et votre scène. La scène est à vous ; si elle montre des
  textures du jeu ou d'un pack, leurs droits s'appliquent.
- Si la scène a des scripts, le mod exporté contient aussi Python (python.exe, ses bibliothèques et sa bibliothèque standard, réduite), pris dans le Blender installé : licence
  PSF-2.0 (`Python-2.0`), dont le texte est dans `python-windows-x64.zip`. S'y ajoutent *libffi* (MIT) et le *Visual C++ Runtime* de Microsoft (`vcruntime140*.dll`), que Blender
  distribue de la même façon : ses conditions sont celles de Microsoft.

## Ce que vous pouvez distribuer

- **Le mod (`.jar`)** : oui, sous GPL-3.0-or-later, avec ses sources. Il contient `LICENSE` et ce fichier.
- **Le Blender adapté (`runtime/`)** : sous GPL, à condition de fournir les sources complètes correspondantes (le commit
  de Blender ci-dessus, ses bibliothèques, `blender/` de ce projet et les scripts de build), et toutes les notices.
  Dans son état actuel, `runtime/` **n'est pas une archive prête à publier** : il pointe vers votre build local par
  jonctions et liens physiques. Certains composants optionnels des fabricants de cartes graphiques ont leurs propres
  conditions : vérifiez `license.md` avant toute publication.

Ce fichier décrit les licences telles que nous les comprenons ; ce n'est pas un avis juridique.
