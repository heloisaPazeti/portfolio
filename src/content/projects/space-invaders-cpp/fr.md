---
title: "Space Invaders"
description: "Un clone du jeu d'arcade classique, développé de zéro en C++ moderne, sans moteur de jeu."
language: "cpp"
order: 1
cover: "/projects/space-invaders-cpp/cover.png"
tech: ["C++", SDL]
repo: "https://github.com/heloisaPazeti/space-invaders-cpp/"
---

# Space Invaders (C++20 / SDL2)

Un clone du jeu d'arcade classique, développé de zéro en C++ moderne, **sans moteur de jeu**. SDL2 est utilisée uniquement pour la fenêtre, les entrées clavier, le rendu graphique et la sortie audio. Tout le reste est écrit à la main : la boucle de jeu, les collisions, la formation d'envahisseurs, les barrières destructibles et même les effets sonores.

Il s'agit d'un projet d'apprentissage, réalisé pour pratiquer le C++. C'est un projet de fan non officiel, sans affiliation avec Taito.

![Gameplay](./gameplay.png)

## Fonctionnalités

- Boucle de jeu à pas de temps fixe (60 mises à jour par seconde), garantissant une logique déterministe
- Formation de 5x11 envahisseurs qui avance par étapes et accélère à mesure que les envahisseurs sont éliminés
- Barrières destructibles : les dégâts sont suivis pixel par pixel
- OVNI bonus rapportant un nombre aléatoire de points
- Vies, score et vagues qui deviennent plus rapides et commencent plus bas
- Effets sonores synthétisés en code (ondes carrées et bruit), sans fichiers audio
- Police bitmap intégrée pour l'interface du jeu, sans bibliothèque de polices
- Fonctionne sans son si aucun périphérique audio n'est disponible

## Commandes

| Touche | Action |
|------------|-----------------------------------------|
| Left / A   | Se déplacer vers la gauche |
| Right / D  | Se déplacer vers la droite |
| Space      | Tirer |
| Enter      | Lancer la vague suivante / recommencer après un game over |
| M          | Activer / désactiver le son |
| Esc        | Quitter |

## Compilation

Prérequis : un compilateur C++20, CMake 3.16 ou supérieur, SDL2 et SDL2_image.

```bash
# Arch Linux
sudo pacman -S base-devel cmake sdl2 sdl2_image

# Debian / Ubuntu
sudo apt install build-essential cmake libsdl2-dev libsdl2-image-dev

# Fedora
sudo dnf install gcc-c++ cmake SDL2-devel SDL2_image-devel

# macOS (Homebrew)
brew install cmake sdl2 sdl2_image
```

```bash
cmake -S . -B build
cmake --build build
./build/space_invaders
```

La compilation par défaut est optimisée. Pour une compilation de débogage, ajoutez `-DCMAKE_BUILD_TYPE=Debug` à la première commande.

Sous Windows, installez les bibliothèques avec [vcpkg](https://vcpkg.io) (`vcpkg install sdl2 sdl2-image`) et configurez avec `-DCMAKE_TOOLCHAIN_FILE=<vcpkg root>/scripts/buildsystems/vcpkg.cmake`.

Développé et testé sous Arch Linux. Les autres plateformes devraient fonctionner, mais n'ont pas été testées. Le jeu localise ses ressources par rapport à l'exécutable, ce qui permet de le lancer depuis n'importe quel répertoire.

## Structure du projet

```
include/   Fichiers d'en-tête
src/       Implémentations
assets/    Feuilles de sprites et crédits
docs/      Médias du README
```

| Partie | Responsabilité |
|-----------------|-----------------------------------------------------------------------|
| `Game` | Boucle principale, machine à états du jeu, gère tous les objets du jeu |
| `Renderer` | Fenêtre et moteur de rendu SDL (RAII) ; seul code responsable du dessin |
| `Texture` | Wrapper RAII pour une image sur le GPU |
| `Input` | État du clavier : touches maintenues et touches venant d'être pressées |
| `Player` | Le canon : déplacement et protection après avoir été touché |
| `InvaderGrid` | Toute la formation : déplacements par étapes, accélération et choix des envahisseurs pouvant tirer |
| `Invader` | Un envahisseur : position, hitbox et points |
| `Bullet` | Un projectile utilisé par les deux camps |
| `Ufo` | Le vaisseau bonus |
| `Barrier` | Bouclier destructible, un pixel à la fois |
| `Explosion` | Effet visuel bref |
| `Text` | Police bitmap de 3x5 pixels |
| `Synth` | Génère les effets sonores sous forme d'échantillons bruts (sans SDL) |
| `Mixer` | Mélange plusieurs sons en un seul flux (sans SDL) |
| `Audio` | Ouvre le périphérique audio et joue les sons |
| `Config` | Toutes les constantes modifiables (vitesses, tailles, points...) |
| `Sprites` | Coordonnées de chaque sprite dans les feuilles de sprites |

## Notes techniques

- **Pas de temps fixe.** `Game::run` accumule le temps réel écoulé et fait avancer la logique par étapes identiques de 1/60 s, tout en dessinant aussi souvent que l'écran le permet.
- **RAII partout.** Les ressources SDL (fenêtre, moteur de rendu, textures, surfaces, périphérique audio et verrou) sont gérées par des objets qui les libèrent dans leurs destructeurs. Aucun `new` ou `delete` manuel n'est utilisé.
- **Déplacement de la formation.** Les envahisseurs se déplacent ensemble par petits bonds ; l'intervalle entre les bonds diminue à mesure que les envahisseurs sont éliminés, comme dans le jeu d'arcade original.
- **Barrières au niveau du pixel.** Chaque barrière est une copie des pixels du sprite intact. Un projectile efface un cercle irrégulier de pixels à l'endroit où il touche la barrière.
- **Audio procédural.** Les effets sont générés à partir d'ondes carrées et de bruit, puis mixés en temps réel dans le callback audio de SDL, avec un verrou protégeant le mixeur partagé.

## Crédits et licences

- **Code :** licence MIT, voir [`LICENSE`](LICENSE).
- **Art :** *Invaders From Outerspace - Full Project Asset Pack* de [Comp-3 Interactive](https://comp3interactive.itch.io/invaders-from-outerspace-full-project-asset-pack). L'art **n'est pas** couvert par la licence MIT. Voir [`assets/CREDITS.md`](assets/CREDITS.md).
- **Son :** généré par le jeu lui-même, sans fichiers audio.
- **Bibliothèques :** SDL2 et SDL2_image (licence zlib).
- *Space Invaders* est une marque déposée de Taito Corporation.
