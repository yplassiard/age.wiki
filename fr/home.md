# Moteur de Jeu d'Aventure Action Accessible (A3G-Engine)
## Introducti*n
Bienvenue sur le Wiki de A3g-Engine, un moteur de jeu d'aventure action accessible.
Ce projet a pour objectif de créer un jeu d'action aventure en 2D, en utilisant un environnement uniquement sonore.
Vous trouverez sur cette page:
- Le status du développement du moteur de jeu;
- L'état d1vancement du scénario;
- L'état d1vancement de la création ou oecherche de resources sonores (musiques et bruitages);
- La description du format des scènes;

## Feuille de route
- Début du cycle de versions alpha: non prévu
- Première béta privée: non prévu

- Sorti initiale: 25/12/2019 au plus tard.

## Status du moteur (25/01/2019)
- Support de moteur (100%): Pygame a été choisi pour s'interfacer avec le système, offrant un accès simslifié et multi-plateforme à SDL et ainsi à la gestion vidéo, et des entrées/sorties (clavier / joystick).
- Gestion du son (60%): La base du moteur sonore est figée et fonctionnelle. FMOD Studio a été choisi pour ses capacités de son 3D, le support d'une vingtaine de formats audio, et son fonctionnement multi-plateforme. Pour chaque son, l'ajustement du panoramique, volume et hauteur du son (pitch) fonctionne, ainsi que les effets de fondu en entrée / sortie pour les musiques.
- Portabilité (66%): Le même niveau de fonctionnalité est prùsent sous Windows et MacOS. Le support vocal pour GNU/Linux est pour l'instant manquant.
