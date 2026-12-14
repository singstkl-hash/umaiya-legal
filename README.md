# Pages légales — Umaiya et Garantia

Pages publiques d'[Umaiya 旨屋](https://github.com), l'application pour
apprendre le japonais en cuisinant, et de Garantia, l’application de suivi des
garanties et justificatifs.

- `index.html` — politique de confidentialité
- `conditions-utilisation.html` — conditions générales d'utilisation
- `assistance/` — assistance et questions fréquentes
- `en/` — les trois pages en anglais (`index.html`, `terms.html`, `support/`),
  reliées aux pages françaises par un lien en tête de page
- `garantia/` — politique de confidentialité et assistance de Garantia en
  français (`index.html`, `assistance/`) et en anglais (`en/`)
- `lingo-quiz-arena/` — politique de confidentialité et assistance de Lingo Quiz
  Arena, même organisation que `garantia/`. Source : `store/politique-confidentialite.md`
  et `store/support.md` du projet LingoQuizArena
- `memoryviva/` — confidentialité, assistance (`assistance/`) et conditions
  (`conditions/`) de MemoryViva, et les trois mêmes pages en anglais (`en/`,
  `en/support/`, `en/terms/`)

Ce dépôt ne contient **que** ces pages. Le code de l'application reste privé.

Les pages Garantia sont publiées aux URL `/garantia/`, `/garantia/assistance/`,
`/garantia/en/` et `/garantia/en/support/` sur GitHub Pages. Celles de Lingo Quiz
Arena suivent le même schéma sous `/lingo-quiz-arena/`.

## Publication

Servi par GitHub Pages depuis la branche `main`, dossier racine.
Réglage : **Settings → Pages → Source : Deploy from a branch → main / (root)**.

## Mise à jour

La version de référence de chaque page est maintenue en Markdown dans le dépôt
de l'application : `docs/politique-confidentialite.md` pour `index.html`,
`docs/conditions-utilisation.md` pour `conditions-utilisation.html`,
`docs/privacy-policy.md` et `docs/terms-of-use.md` pour `en/`. En cas de
modification, reporter le texte ici et actualiser la date de mise à jour
affichée en haut de la page HTML correspondante.
