# Jeu du serpent

Jeu du serpent (Snake) en **C++** avec la bibliothèque graphique **SFML**, réalisé en licence SMI (semestre 5).

## Principe
Le serpent se déplace sur une grille de 600 × 600 pixels bordée de murs, mange des fruits placés au hasard et grandit à chaque fruit.

## Organisation du code
| Fichier | Rôle |
|---|---|
| `main.cpp` | Fenêtre, boucle de jeu et gestion des événements |
| `Serpent.cpp/.hpp` | Corps du serpent, déplacement et collisions |
| `Fruit.cpp/.hpp` | Apparition aléatoire des fruits |
| `Position.cpp/.hpp`, `Direction.cpp/.hpp` | Coordonnées et directions |

## Compiler
Ouvrir `ProjetC++/ProjetC++.sln` avec Visual Studio (SFML 2.x configurée), puis compiler en x64. Les DLL SFML nécessaires sont fournies dans `ProjetC++/`.

Commandes : flèches du clavier.
