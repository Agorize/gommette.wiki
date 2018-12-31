# Guide de contribution UiKit - Agorize-Gomette
- Faire un fork du projet https://github.com/Agorize/agorize-uikit
- Récupérer son fork en locale, avec `git clone git@github.com:monNomUtilisateur/gommette.git`
- `cd gommette`
- Créer le remote upstream basé sur le repo original 
`git remote add upstream git@github.com:Agorize/agorize-uikit.git`
- Installer les packages avec yarn, `yarn install`
- Pour proposer un fix, ou feature ou autre, créer une branch, à partir de la branch dev du remote upstream, en suivant la convention de nommage qui suit.
- Pour une feature ,une branch `feature/leNomDuScope` basé sur `upstream/dev`
- Pour un fix, une branch `fix/leNomDuScope` basé sur `upstream/dev`
- Pour un hotfix, une branch `hotfix/leNomDuScope` basé sur `upstream/hotfix` (pensé à bien se mettre à jour sur la branch hotfix par rapport à master) 
- Pour des poc, une branch `poc/leNomDuScope` 
- Toujours faire les commit à partir de commitizen pour avoir une release qui se fait automatiquement
`yarn commit` ou `git-cz`
- 1 fonctionnalité = 1 Pull Request
- Pour créer sa pull request, 
`git push origin leNomDeMaBranch`
- Sur github, sur le repo [GitHub - Agorize/gommette](https://github.com/Agorize/gommette), cliquer sur « Compare & Pull request »
[image:1EA59017-BF29-47B3-8FC0-BCCB56358BE0-2537-0000060202ECBCD0/Capture d’écran 2018-11-12 à 11.06.56.png]
- Ajouter les labels correspondant 
- Ensuite après relecture de la future PR, créer la Pull Request en cliquant sur « Create pull request »
[image:BFA95F58-83B1-42D0-8323-FC62F999CDC0-2537-0000061DEAB95E46/Capture d’écran 2018-11-12 à 11.09.33.png]

## Faire un composant Vue Js
- Établir les specs du composant en amont sur un fichier Readme (par exemple avec Bear)
- Présenter les specs aux front (réunion de 15 minutes max) pour les faire valider.
- Pour générer le composant avec son dossier, son fichier .vue, son fichier de test, ses render cases, son readme, utiliser hyphen avec la commande
`yarn run gen component new`
- Respecter le nom des composants Vue Styleguide [Style Guide — Vue.js](https://vuejs.org/v2/style-guide/)
- Mettre dans le fichier de readme, les specs du composant préalablement définies
- Rajouter son composant dans la liste des composants dans index.js pour être exporter
- Tester son composant avec Jest et tester avec la commande 
`yarn test`
- Doit passer le Linter eslint avec configuration standard javascript 
`yarn lint`
- Nos composants doivent tous être accessible AAA, et doivent être valide avec jest-axe [GitHub - nickcolley/jest-axe: Custom Jest matcher for aXe for testing accessibility ♿️🃏](https://github.com/nickcolley/jest-axe)
- Le mettre sur la doc styleguidist avec plusieurs exemples s’il le faut
- Documenter les props pour styleguidist

## Mettre du style dans le composant
- Le tag parent doit avoir la classe go
- Toutes les classes doivent être 
- Le style doit être écrit en BEM

## Merger une PR
- Pour merger sur dev, faire un squash.
- Pour merger sur master, faire un rebase.

## Être accessible AAA
- Regarder axe core
- Être sûr de bien respecter la checklist [WCAG 2.0 checklist - a free and simple guide to WCAG 2.0](https://www.wuhcag.com/wcag-checklist/)

## Test unitaire de composants Vue.js
- Tester toutes les méthodes
- Tester les computed
- Tester le rendu
- Tester l’accessibilité avec jest-axe