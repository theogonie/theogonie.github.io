# Page de présentation des extensions Zotero

Une page statique qui présente six extensions pour Zotero : ZotGrid, ZotEpub, ZotFocus, ZotNV, ZotVocab et ZotMots.

- `index.html` : la page en français.
- `en.html` : la même page en anglais.
- `style.css` : la feuille de style, commune aux deux, avec un thème clair et un thème sombre. Elle est volontairement dépouillée, dans l'esprit des fenêtres de Zotero : page blanche, police du système, filets fins, un seul bleu pour ce qui se clique.
- `assets/` : les logos (SVG) et une capture par extension (WebP).
- `.nojekyll` : dit à GitHub Pages de servir les fichiers tels quels.

La page n'a ni script, ni police téléchargée, ni requête vers un autre site : elle s'ouvre aussi en double-cliquant sur `index.html`.

## Mettre à jour

- **Texte** : modifier `index.html` et `en.html` ensemble, section par section. Les deux pages ont la même structure.
- **Captures** : remplacer le fichier dans `assets/` en gardant son nom, et reporter sa largeur et sa hauteur dans les attributs `width` et `height` des deux pages. Les captures viennent des dépôts des extensions, faites sur des données d'essai.
- **Logos** : copies de `icons/icon.svg` de chaque extension.
- **Liens** : le bouton « Télécharger » pointe vers `releases/latest` de chaque dépôt, donc toujours vers la dernière version ; rien à changer à chaque publication.

## Publier avec GitHub Pages

Dans les réglages du dépôt : Pages → « Deploy from a branch » → branche `main`, dossier `/ (root)`.

## Licence

Les logos et les captures viennent des dépôts des extensions et suivent leurs licences. La licence du texte de la page reste à choisir.
