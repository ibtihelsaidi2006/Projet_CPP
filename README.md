# Projet_CPP

# Gestion des Résultats des Étudiants

## Description du projet

Ce projet consiste à développer une application console en **C++** permettant de gérer les résultats académiques des étudiants d'une classe et de générer automatiquement un **procès-verbal (PV) des résultats**.

L'application permet de gérer les étudiants, les enseignants, les matières, les groupes de modules, les notes et de calculer les moyennes ainsi que les mentions des étudiants.

## Objectifs

- Gérer les informations des étudiants et des enseignants.
- Organiser les matières en groupes de modules.
- Ajouter, supprimer, modifier et rechercher les données.
- Calculer les moyennes des matières et des groupes de modules.
- Déterminer le résultat final et la mention de chaque étudiant.
- Générer un procès-verbal (PV) des résultats.

## Technologies utilisées

- **Langage :** C++
- **IDE :** Code::Blocks
- **Bibliothèque standard :** STL (`std::vector`, `std::string`, etc.)
- **Gestion de versions :** Git et GitHub

## Fonctionnalités principales

### 1. Gestion des données
- Ajout des étudiants et des enseignants.
- Gestion des matières et des groupes de modules.
- Ajout, modification et suppression des notes.
- Recherche et affichage des informations.

### 2. Calcul des moyennes

**Moyenne d'une matière :**

La moyenne est calculée en fonction des coefficients des types de notes présents.

| Type de note | Coefficient |
| DS | 0.3 |
| TP | 0.2 |
| Examen | 0.5 |

**Moyenne d'un groupe de modules :**

Calculée à partir des moyennes des matières, pondérées par leurs coefficients.

**Moyenne générale :**

Calculée à partir des moyennes des groupes de modules, pondérées par leurs coefficients.

### 3. Résultat et mention

| Moyenne générale | Résultat | Mention |
| Moins de 10 | Ajourné | Aucune |
| [10, 12[ | Admis | Passable |
| [12, 14[ | Admis | Assez Bien |
| [14, 16[ | Admis | Bien |
| [16, 18[ | Admis | Très Bien |
| [18, 20] | Admis | Excellent |

Toutes les moyennes sont affichées avec deux décimales.

## Règles de gestion

- Les notes doivent être comprises entre 0 et 20.
- Les coefficients doivent être strictement positifs.
- Les identifiants doivent être uniques.
- Un étudiant appartient à un seul groupe.
- Une matière sans note est considérée comme ABS dans le PV et sa moyenne est prise égale à 0.
- Les valeurs invalides déclenchent une exception `std::invalid_argument`.

## Installation et exécution

### Prérequis
- Code::Blocks avec un compilateur GCC/MinGW.
- Git installé sur votre ordinateur.

### Récupération du projet

```bash
git clone https://github.com/Ranim-Mahjoub/Project_CPP.git
cd GestionResultats
```

### Compilation

Ouvrir le fichier `.cbp` dans Code::Blocks, puis :

1. Cliquer sur **Build**.
2. Vérifier l'absence d'erreurs.
3. Cliquer sur **Run** pour exécuter l'application.

## Organisation Git

Le travail collaboratif est organisé avec Git et GitHub.

Branches recommandées :

- `main` : version stable du projet.
- `member1/nour` : travail du membre 1.
- `member2/ranim` : travail du membre 2.
- `member3/ibtihel` : travail du membre 3.
- `member4/tasnim` : travail du membre 4.

Chaque membre développe sa partie sur sa propre branche avant son intégration dans `main`.

## Équipe

Projet réalisé par une équipe de 4 étudiants dans le cadre du cours de programmation C++.

| Membre | Responsabilité |
| M1:Nour Chaouch | Classes `Personne`, `Etudiant`, `Enseignant` |
| M2:Ranim Mahjoub | Classes `Matiere`, `GroupeModule`, `Groupe`, `Note` |
| M3:Ibtihel Saidi | Classe `GestionResultats` et calcul des moyennes |
| M4:Tasnim Rebaii | Menu console, gestion des données et affichage du PV |


## Auteur et cadre académique

Projet universitaire – Programmation C++.

**Année universitaire : 2026/2027**
