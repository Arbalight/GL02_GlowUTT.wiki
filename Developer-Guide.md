# Guide du Développeur

Bienvenue dans le Guide du Développeur pour **GL02_GlowUTT**. Ce guide fournit des instructions pour comprendre, maintenir et améliorer le projet.

## 1. Aperçu du Projet
**GL02_GlowUTT** est un projet qui permet de faciliter la gestion des salles d'un établissement scolaire (réservation des salles, visibilité des disponibilités etc.) et ce via la gestion des fichiers CRU. L'application prend en charge la gestion des salles, la visualisation des données et l'analyse des fichiers.

## 2. Structure du Projet
Le projet est organisé comme suit :

```
gl02_GlowUTT/                    
├── data/                        # Contient des exemples de données et de fichiers
│   ├── AB/                      # Sous dossier (trié par ordre alphabétique)
│       ├── edt.cru              # Exemple de fichier de gestion des salles   
├── spec/                        # Tests unitaires
│   ├── parser_spec.js           # Tests de la classe CruParser et outils associés
│   ├── jasmine.json             # Configuration pour Jasmine   
├── src/                         # Répertoire contenant le code source
│   ├── CruParser.js             # Gestion et parsing des fichiers CRU
│   ├── main.js                  # Gestion des commandes 
│   ├── core/                    # Fonctions utilitaires
│   │   ├── cru_tools.js         # Outils spécifiques au projet
│   ├── model/                   # Classes utilitaires
│   │   ├── session.js           # Classe Session
│   │   ├── course.js            # Classe Course   
├── package.json                 # Métadonnées et dépendances du projet
├── README.md                    # Informations sur le projet

```

## 3. Dépendances
Le projet utilise les dépendances suivantes :

- [@caporal/core](https://www.npmjs.com/package/@caporal/core) : Gère les commandes de ligne de commande (CLI) avec des fonctionnalités avancées comme les arguments et options.
- [fs](https://www.npmjs.com/package/fs) : Fournit des outils de base pour la manipulation des fichiers et répertoires.
- [ical.js](https://www.npmjs.com/package/ical.js) : Gère la création et la manipulation de fichiers iCalendar.
- [jasmine](https://www.npmjs.com/package/jasmine) : Framework de tests unitaires pour Node.js.

## 4. Normes de Codage
Pour maintenir la qualité et la cohérence du code :

- Suivez le guide d'un standard reconnu.
- Donnez des noms compréhensibles aux variables et fonctions
- Ajoutez des commentaires clairs à tous les modules et fonctions.

## 5. Comment Contribuer
Pour contribuer au projet :

Clonez le dépôt :
```bash
git clone <repository-url>
cd gl02_GlowUTT
```

Installez les dépendances :
```bash
npm install
```

Créez une nouvelle branche :
```bash
git checkout -b feature/votre-fonctionnalité
```

Effectuez et testez vos modifications localement :
```bash
npm start
```

Validez et poussez vos modifications :
```bash
git add .
git commit -m "Ajout : votre-fonctionnalité"
git push origin feature/votre-fonctionnalité
```

Ouvrez une pull request pour revue.

## 6. Directives de Tests

### Tests Manuels

Préparez un fichier GIFT ou utilisez `data/AB/edt.cru`. 

Exécutez l'application :
```bash
npm start
```

Vérifiez les résultats dans le terminal ou dans les fichiers générés.

## 7. Évolutions Futures
Suggestions d'améliorations :

- **Tests Automatisés** : Implémentez une couverture de tests complète.
- **Gestion des Erreurs** : Améliorez les messages pour les entrées invalides ou les erreurs système.
- **Interface Web** : Créez une interface graphique pour remplacer les interactions dans le terminal.

## 8. Prise en Main pour les Développeurs

### Configuration de l’Environnement

Installez **Node.js**

Installez les dépendances :
```bash
npm install
```

### Comprendre les Modules Clés

- **CruParser.js** : Analyse des fichiers CRU.
- **course.js** : Classe de gestion des cours.
- **session.js** :  Classe de gestion des sessions.
- **main.js** : gestion des différentes commandes qui peuvent être entrées par les utilisateurs


### Documentation des framework utiles :
- [caporal](https://caporal.io/guide/)
- [jasmine](https://jasmine.github.io/pages/getting_started.html)
- [ical](https://www.npmjs.com/package/ical)
- [fs](https://nodejs.org/api/fs.html)
- [os](https://nodejs.org/api/os.html)
- [path](https://nodejs.org/api/path.html)

### Test Local

Utilisez `data/ab/edt.cru` pour tester les fonctionnalités.

## 9. Contact
Pour toute question ou support, contactez les auteurs du projet :

- **Eliot HUGOT**
- **Sophie KHUU**
- **Dacha AVDEEDA**
- **Solène DERNIAUX**