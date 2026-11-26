# AI TRADING INTELLIGENCE 001 — version Web 0.1

## Contenu
- `index.html` : interface mobile, tableau de bord, liste de marchés, graphique et indicateurs calculés sur une série synthétique.
- `manifest.webmanifest` : métadonnées d'installation PWA.
- `sw.js` : cache hors-ligne minimal.
- `icon.svg` : icône de l'application.

## Important
Cette version est un prototype de démonstration. Les prix et les séries sont fictifs/synthétiques. Aucun flux de marché réel, service d'IA, actualité, compte de courtage ou ordre n'est connecté. Les signaux sont aléatoires et ne constituent pas des recommandations financières.

## Mise en ligne nécessaire
Pour installer la PWA depuis Chrome Android, les fichiers doivent être publiés sur une adresse HTTPS. Ouvrir le site publié dans Chrome, puis utiliser le menu ⋮ > Installer l'application (ou Ajouter à l'écran d'accueil, selon Chrome).

Les notifications de cette version sont des notifications locales de test déclenchées depuis la page. Les notifications push même lorsque la page est fermée nécessitent un serveur push, une souscription et un backend sécurisé, non inclus ici.

## Fichiers
Ouvrir `index.html` localement permet de voir l'interface, mais l'installation PWA, le service worker et les notifications nécessitent un hébergement HTTPS.
