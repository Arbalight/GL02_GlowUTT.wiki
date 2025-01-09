# Organisation du programme

Le programme est composé de plusieurs fichiers et dossier :
- `main.js`, contenant les commandes du programme qui tourne via caporal
- `CruParser.js`, le parseur qui extrait les données des fichiers `.cru`
- `course.js` et `session.js`, contenu dans le dossier `model`, qui contiennent les classes respectives
- `cru_tools.js`, contenu dans le dossier `core`, qui définit les fonctions utilisées dans le `main.js`
- `parser_spec.js`, contenu dans le dossier `spec`, qui définit les tests unitaires

## Dépendances

Le projet fait appel à plusieurs bibliothèques et framework : 
- FileSystem `fs`: lecture et écriture de fichiers
- Path `path` : pour travailler avec le path du projet et de ses fichiers
- OS `os` : obtenir le path du dossier `home`de l'ordinateur
- ical `ical` : création d'objet ical et de fichier `.ical`
- [Caporal](https://caporal.io/guide/) permettant de créer des applications via ligne de commande
- [Jasmine](https://jasmine.github.io/setup/nodejs.html) pour les tests unitaires

# Pistes d'évolution à moyen terme