# Organisation du programme

Le programme est composé de plusieurs fichiers :
- `main.js`, contenant les commandes du programme
- `VpfParser.js`, le parseur qui extrait les données des fichiers `.cru`
- `course.js`et `session.js`, qui contiennent les classes respectives
- `cru_tools.js`, qui définit les fonctions utilisées dans le `main.js`
- `parser_spec.js`: tests unitaires

## Dépendances

Le projet fait appel à plusieurs bibliothèques : 
- FileSystem `fs`: lecture et écriture de fichiers
- Path `path` : pour travailler avec le path du projet et de ses fichiers
- OS `os` : obtenir le path du dossier `home`de l'ordinateur
- ical `ical` : création d'objet ical et de fichier `.ical`

# Pistes d'évolution à moyen terme