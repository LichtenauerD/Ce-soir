# Ce soir ? : guide de reprise

Prototype de web app (PWA) pour choisir un film à plusieurs en swipant. Code entièrement dans `index.html` (HTML, CSS et JavaScript sans framework ni build). Hébergement prévu sur GitHub Pages, installation sur iPhone via Safari, « Sur l'écran d'accueil ».

## Règles produit décidées

- Cible : iPhone, usage personnel entre proches, pas de compte Apple Developer, donc web app.
- Groupe permanent, 6 personnes maximum, code court à 6 caractères ou lien `?rejoindre=CODE`. Pas de mot de passe, juste un prénom (doublons de prénoms acceptés).
- N'importe quel membre lance la séance du soir. Usage visé : tout le monde sur le canapé, 2 minutes de swipe.
- Swipe : droite = oui, gauche = next, bas = bof (neutre). Bouton retour sur le dernier swipe. Boutons en secours.
- Match : unanimité stricte, la séance s'arrête au premier match.
- Compromis : à partir de 40 films swipés, le premier film avec au moins un oui et aucun next (les autres en bof) devient le match. Même règle si les films disponibles sont épuisés avant 40.
- Ordre des films : d'abord connus et récents, puis adaptation aux swipes. Trois next d'affilée : l'appli repère les caractéristiques communes (genre, pays, époque) et s'en éloigne.
- Filtres de séance : thème (genres, plusieurs possibles, ou Surprise), durée max, période.
- Profil : 3 films préférés au premier lancement (comme le choix d'artistes sur Spotify), films déjà vus (exclus des propositions), goûts appris, historique des soirées.
- Plateformes cochées par personne, on propose les films disponibles sur au moins une plateforme du groupe, en France.
- Films uniquement pour l'instant (pas de séries).
- Direction artistique : inspirée des plateformes de streaming, bleu et violet, onglets en bas, plein écran iPhone (zones sûres).
- Ton des textes : sobre, virgules plutôt que tirets cadratins.

## État actuel (v0.3.2)

- Catalogue d'essai de 83 films saisi à la main (tableau `RAW`). Disponibilités sur les plateformes tirées au hasard de façon déterministe (`f.av`).
- Pas de serveur : les autres membres sont des « membres de test » simulés sur le téléphone (`makeBot`, `botVote`), avec des goûts aléatoires.
- Données gardées dans `localStorage` (`cesoir.v1`).
- Affiches : dessinées en CSS (`poster()`), à partir des couleurs du genre principal. Le CSS prévoit déjà une `<img>` par-dessus (`.poster img`) pour de vraies affiches.
- Liens de l'écran de match : recherche ou accueil de chaque plateforme, pas de lien direct vers le film.

## Repères dans le code

- `RAW`, `FILMS`, `BY` : catalogue. `PLATS` : plateformes. `PAL` : couleurs par genre.
- `S` : état sauvegardé (me, group, history, filters). `sess` : séance en cours (non sauvegardée).
- `candidates()`, `score()`, `pick()` : sélection et ordre des films. `learn()` et `tasteOf()` : goûts.
- `vote()`, `findMatch()`, `compromise()`, `undo()` : logique de séance.
- `V` : un objet de fonctions qui rendent chaque écran. `A` : actions déclenchées par `data-a` sur les éléments cliqués.
- `bindCard()` et `fly()` : gestes de swipe (événements pointer).
- `sw.js` : cache hors connexion. Changer le nom du cache (`cesoir-vN`) à chaque version.

## Pistes suivantes

1. Vrai multijoueur : un backend temps réel (Firebase Firestore ou Supabase) pour le groupe, les votes et l'écran de match en direct sur tous les téléphones.
2. Vraies données : un catalogue de films avec affiches et disponibilités réelles en France, via une base de films externe (vérifier ses conditions d'utilisation, l'attribution exigée et la durée de stockage autorisée, et ne jamais publier de clé d'API dans un dépôt public).
3. Liens directs vers le film sur chaque plateforme.
4. Bande-annonce intégrée au lieu d'une recherche YouTube.

## Tester

Servir le dossier en local (`python3 -m http.server`) et ouvrir `index.html` en vue mobile. Dans l'onglet Groupe, ajouter des membres de test pour essayer le match.
