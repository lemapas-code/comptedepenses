# Compte de dépenses

Page web qui remplit une copie du formulaire Excel de compte de dépenses et prépare le courriel.

## Mise en ligne avec GitHub Pages

1. Créez un dépôt public et déposez-y tous les fichiers de ce dossier, à la racine.
2. Dans le dépôt : Settings, Pages, Source « Deploy from a branch », branche `main`, dossier `/ (root)`, Save.
3. Après quelques minutes, l'adresse est `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/`.

## Fichiers

- `index.html` : la page
- `calcul.js` : listes, taux, formules et remplissage de l'Excel
- `modele.json` : le formulaire vierge, sans la liste des administrateurs
- `jszip.min.js` : bibliothèque JSZip 3.10.1 (licence MIT ou GPLv3)

## Données

Les comptes restent dans le navigateur de la personne (`localStorage`). Rien n'est envoyé à un serveur.
Ne déposez jamais de formulaire rempli, de reçu ou le fichier Excel original dans ce dépôt : il contient une liste cachée de noms et de codes postaux.

## Changer un taux

Les taux sont à deux endroits : `calcul.js` et les formules du formulaire dans `modele.json`. Les deux doivent changer ensemble.
