# The Binding of Wolf3d

*The Binding of Isaac* vu à la première personne : un moteur de raycasting façon Wolf3D, écrit en C avec la CSFML. Projet Epitech (Wolf3D), 2025.

![En jeu : une salle du sous-sol, la vie, les statistiques et la minicarte](Screenshots/screenshot_Wed_Jun__4_12%3A21%3A12_2025.png)

## Ce qu'il y a dedans

- **Raycasting** : murs et sols texturés, sprites remis à l'échelle selon la distance, bloom en shader GLSL (`shaders/`).
- **Des parties générées** : chaque étage est tiré au hasard, salle par salle (salle d'objet, boss, boutique, sacrifice…), avec une minicarte.
- **Des ennemis avec leur propre IA** : mouches, slimes, blobs, Fatty, Loki, King Fly…
- **Objets et ramassables** : une quinzaine d'objets qui modifient les statistiques (Sad Onion, Polyphemus, Cricket's Head…), des cœurs, des pièces, des bombes et des clés.
- **Sauvegarde de la partie** dans `run_saved.w3d`, et un écran de statistiques.
- **Clavier, souris ou manette**, avec des touches qu'on peut réattribuer dans l'écran des commandes.

## Lancer le jeu

Il faut un environnement graphique et la [CSFML](https://www.sfml-dev.org/download/csfml/) (sous Debian ou Ubuntu : `sudo apt install libcsfml-dev`).

```sh
make
./wolf3d
```

Lance-le depuis la racine du dépôt : les ressources sont chargées depuis `assets/`.

## Commandes

| Action | Touche |
| --- | --- |
| Se déplacer | Z Q S D |
| Tirer | Clic gauche |
| Poser une bombe | C |
| Sauter | Espace |
| Pause | Échap |
| Capture d'écran | P |
| Plein écran | F11 |

Les touches de déplacement sont pensées pour un clavier AZERTY. On peut les changer dans l'écran des commandes, et le jeu se joue aussi à la manette.

## Crédits

Projet d'équipe de première année à Epitech Toulouse, publié par [JJE-Corpo](https://github.com/JJE-Corpo).

Les sprites, sons et musiques viennent de *The Binding of Isaac* (Edmund McMillen, Nicalis) et restent la propriété de leurs auteurs. C'est un projet d'école, sans but commercial.
