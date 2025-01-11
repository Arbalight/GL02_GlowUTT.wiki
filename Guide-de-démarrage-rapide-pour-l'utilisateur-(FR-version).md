# Documentation de SRU-Software CLI 

Bienvenue sur le projet **SRU-Software CLI**. <br/>
Cet outil est un projet scolaire qui permet de gérer et d'analyser les sessions de cours, la disponibilité des salles et les données de planification à partir d'une base de données locale.

## Exigences / Installation

Pour utiliser cet outil, vous devez installer NodeJS sur votre ordinateur. <br/>
Ensuite, vous pouvez cloner ce dépôt dans la branche `main`. <br/>
Ouvrez maintenant un terminal et placez-vous dans le répertoire du projet, puis appuyez sur la commande suivante pour installer les dépendances du projet :
```bash
npm install
```

Vous aurez besoin des dépendances suivantes pour utiliser cette application :
* [caporal](https://caporal.io/guide/)
```bash
npm install @caporal/core
```
* [jasmine](https://jasmine.github.io/pages/getting_started.html)
```bash
npm install --save-dev jasmine
```
* [ical](https://www.npmjs.com/package/ical)
```bash
npm install ical
```
* [prompt-sync](https://www.npmjs.com/package/prompt-sync)
```bash
npm install prompt-sync
```

Une fois terminé, vous pouvez utiliser l'outil en utilisant le point d'entrée du programme, `main.js` :
```bash
node src/main.js <command>
```
ou vous déplacez dans le dossier src pour accéder directement au `main.js` : 
```bash
cd src
node main.js <command>
```

---
## ¨Présentation des commandes

Ce CLI comprend les commandes suivantes :

1. [salles](#salles) - Affiche toutes les sessions d'un cours donné avec les salles associées.
2. [capacite](#capacite) - Affiche le nombre maximum de sièges dans une salle donnée.
3. [dispo_salle](#dispo_salle) - Affiche toutes les salles libres gratuites d'une salle spécifique.
4. [dispo_creneau](#dispo_creneau) - Affiche toutes les salles non réservées pour un créneau horaire donné.
5. [export](#export) - Exporte les sessions d'un cours donné vers un fichier iCalendar.
6. [visu](#visu) - Visualise les statistiques de distribution des chambres pour une période donnée.
7. [classement](#classement) - Affiche les statistiques des salles triées par capacité.

---

### 1. `salles` (SPEC 1)
**Description**  
Affiche toutes les sessions d'un cours spécifié ainsi que les salles dans lesquelles elles sont programmées.<br/>

**Arguments**
- <course> - Le nom du cours, par exemple : LE02 <br/>

**Usage**
```bash
node main.js salles <course>
```

### 2. `capacite` (SPEC 2)
**Description**  
Affiche le nombre maximum de sièges dans une salle donnée. <br/>

**Arguments**
- <room_name> - Le nom de la salle, par exemple : A001 <br/>

**Usage**  
```bash
node main.js capacite <room_name>
```

### 3. `dispo_salle` (SPEC 3)
**Description**  
Affiche toutes les salles libres gratuites d'une salle spécifique. <br/>

**Arguments**
- <room_name> - Le nom de la salle, par exemple :  S103 <br/>

**Usage**  
```bash
node main.js dispo_salle <room_name>
```

### 4. `dispo_creneau` (SPEC 4)
**Description**  
 Affiche toutes les salles non réservées pour un créneau horaire donné. <br/>

**Arguments**  
- `<day>` - Le jour du créneau en français, par exemple : Lundi <br/>

**Options**  
- `-t, --time` - Spécifie les heures de début et de fin au format « HH:MM-HH:MM », par exemple : « 10:30-12:00 ». <br/>

**Usage**  
```bash
node main.js dispo_creneau <day> [options]
```

### 5. `export` (SPEC 5)
**Description**  
Exporte les sessions d'un cours donné vers un fichier iCalendar. <br/>

**Arguments**  
- `[course..]` - Le nom des cours à exporter, par exemple, for example: LE02, NF16, ... <br/>
- `-stdy, --start-day <startDay>` - Le premier jour du calendrier à exporter, en français, par exemple : Mardi
- `-endy, --end-day <endDay>` - Le dernier jour du calendrier à exporter, en français, par exemple : Jeudi <br/>

**Usage**  
```bash
node main.js export [course..] [options]
```

### 6. `visu` (SPEC 6)
**Description**  
Visualise les statistiques de distribution des chambres pour une période donnée. (Exporte les données en un fichier HTML) <br/>

**Arguments**  
- `<start_day>` - Le premier jour de la période à exporter, en français, par exemple : Lundi
- `<end_day>` - Le dernier jour de la période à exporter, en français, par exemple  : Vendredi <br/>

**Usage**  
```bash
node main.js visu <start_day> <end_day>
```

### 7. `classement` (SPEC 7)
**Description**  
Affiche les statistiques des salles triées par capacité. <br/>

**Usage**  
```bash
node main.js classement
```


