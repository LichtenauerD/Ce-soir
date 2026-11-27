# Ce soir ?

Appli pour choisir un film à plusieurs : chacun swipe de son côté, dès que tout le groupe dit oui au même film, c'est un match.

## Installer sur iPhone

1. Ouvrir l'adresse GitHub Pages du dépôt dans **Safari**.
2. Bouton Partager, puis « Sur l'écran d'accueil ».

## Version 0.3.2 (prototype)

- Interface façon plateforme de streaming, en bleu et violet : film à la une, rangées de films, top 10, fiche détaillée, 4 onglets (Accueil, Séance, Groupe, Profil).
- Catalogue d'essai de 83 films, plateformes attribuées au hasard, affiches dessinées par l'appli.
- Pas de serveur : les autres membres du groupe sont simulés sur le téléphone.
- Swipe : droite = oui, gauche = next, bas = bof. Compromis possible après 40 films (au moins un oui, aucun next).

## Fichiers

- `index.html` : toute l'appli (interface, catalogue, logique).
- `manifest.json`, `icon-*.png` : installation sur l'écran d'accueil.
- `sw.js` : fonctionnement hors connexion.
- `bebas-neue.woff2` : police du logo (licence SIL OFL, voir `bebas-neue-OFL.txt`).
- `CLAUDE.md` : guide de reprise du développement.
