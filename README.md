# Projet_POO-Gestion_des-_cours
**Une application console de gestion des cours, avec recherche par enseignant, écrite en Java.**

Projet de Programmation Orientée Objet (AN3, École Polytechnique de Yaoundé), réalisé par le **Groupe 9**.

---

## Table des matières

- [Vue d’ensemble](#vue-densemble)
- [Objectifs](#objectifs)
- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Notions du cours utilisées](#notions-du-cours-utilisées)
- [Structure du projet](#structure-du-projet)
- [Compilation et exécution](#compilation-et-exécution)
- [Tests](#tests)
- [Feuille de route et tâches](#feuille-de-route-et-tâches)
- [Améliorations facultatives](#améliorations-facultatives)

---

## Vue d’ensemble

L’application permet d’enregistrer des cours, de les afficher, de les rechercher par enseignant et de les supprimer. L’utilisateur interagit avec un menu en console :

1. Ajouter un cours
2. Afficher les cours
3. Rechercher les cours d’un enseignant
4. Supprimer un cours
0. Quitter

---

## Objectifs

1. **Modéliser** un cours sous forme de classe.
2. **Encapsuler** les données (attributs privés, accès par méthodes).
3. **Séparer les responsabilités** : la donnée, la gestion et l’interface.
4. **Valider les saisies** pour refuser les champs obligatoires vides.
5. **Gérer les erreurs** sans que le programme s’arrête brutalement.

---

## Fonctionnalités

| Fonctionnalité | Entrée | Résultat attendu |
| --- | --- | --- |
| Ajout d’un cours | Intitulé, enseignant | Le cours est enregistré avec un numéro unique |
| Affichage des cours | Aucune | Liste des cours (numéro, intitulé, enseignant) |
| Recherche par enseignant | Nom de l’enseignant | Liste de tous ses cours |
| Suppression d’un cours | Numéro du cours | Le cours est retiré de la liste |
| Vérification des champs | Toute saisie | Un champ vide est refusé avec un message clair |

### Règles de gestion

- L’intitulé et l’enseignant sont obligatoires.
- Une saisie composée uniquement d’espaces est considérée comme vide.
- La recherche ignore la différence entre majuscules et minuscules.
- Si la liste est vide ou si la recherche ne donne rien, un message l’indique.
- La suppression d’un numéro inexistant affiche un message d’erreur.

---

## Architecture

```text
        Main (menu et saisies)
                 |
        GestionCours (liste et traitements)
                 |
        Cours (numéro, intitulé, enseignant)
```

| Classe | Responsabilité | Contenu à prévoir |
| --- | --- | --- |
| `Cours` | Représenter un cours | Attributs privés, constructeur, getters, `toString()`, compteur statique pour le numéro |
| `GestionCours` | Gérer l’ensemble des cours | `ArrayList` de cours ; méthodes ajouter, afficher, rechercher par enseignant, supprimer |
| `Main` | Dialoguer avec l’utilisateur | Menu, lecture avec `Scanner`, affichage des messages |

### Diagramme UML

```text
+------------------------------+
|            Cours             |
+------------------------------+
| - numero : int               |
| - intitule : String          |
| - enseignant : String        |
| - compteur : int (static)    |
+------------------------------+
| + getNumero() : int          |
| + getIntitule() : String     |
| + getEnseignant() : String   |
| + toString() : String        |
+------------------------------+
               * |
                 |  contenus dans
               1 |
+------------------------------+
|         GestionCours         |
+------------------------------+
| - listeCours : ArrayList     |
+------------------------------+
| + ajouter(c : Cours)         |
| + afficher()                 |
| + rechercher(nom : String)   |
| + supprimer(numero : int)    |
+------------------------------+
```

---

## Notions du cours utilisées

| Notion | Partie | Utilisation dans le projet |
| --- | --- | --- |
| Classe, objet, encapsulation | 1 et 3 | Classe `Cours` |
| `if`, `switch`, boucles | 2 | Menu et parcours de la liste |
| `Scanner` | 2 | Saisies au clavier |
| Constructeurs, `this`, `static` | 3 | Création et numérotation des cours |
| `ArrayList` (association 1 vers plusieurs) | 3 | Liste des cours |
| Redéfinition de `toString()` | 4 | Affichage d’un cours |
| Exceptions | 6 | Validation et erreurs de saisie |

---

## Structure du projet

```text
gestion-cours/
├── README.md
├── docs/
│   └── diagramme-uml.png
└── src/
    ├── Cours.java
    ├── GestionCours.java
    └── Main.java
```

---

## Compilation et exécution

Prérequis : le JDK (version 8 ou ultérieure).

```bash
cd src
javac *.java
java Main
```

---

## Tests

| N° | Action | Résultat attendu |
| --- | --- | --- |
| 1 | Afficher sans aucun cours | Message « aucun cours » |
| 2 | Ajouter un cours valide | Confirmation, le cours apparaît dans la liste |
| 3 | Ajouter avec un intitulé vide | Ajout refusé |
| 4 | Ajouter avec un enseignant composé d’espaces | Ajout refusé |
| 5 | Rechercher un enseignant ayant deux cours | Les deux cours s’affichent |
| 6 | Rechercher avec une casse différente | Les mêmes cours s’affichent |
| 7 | Rechercher un enseignant inconnu | Message « aucun résultat » |
| 8 | Supprimer un cours existant | Le cours disparaît |
| 9 | Supprimer un numéro inexistant | Message d’erreur |
| 10 | Saisir des lettres à la place d’un nombre | Message d’erreur, le programme continue |

---

## Feuille de route et tâches

- [ ] **Phase 1 : Conception**
  - Valider les règles de gestion.
  - Dessiner le diagramme UML.
  - Créer la structure du projet et répartir les tâches.

- [ ] **Phase 2 : Classe `Cours`**
  - Déclarer les attributs privés.
  - Écrire le constructeur et les getters.
  - Numéroter automatiquement les cours avec un compteur statique.
  - Redéfinir `toString()`.

- [ ] **Phase 3 : Validation des champs**
  - Refuser un intitulé ou un enseignant vide (`trim()` puis `isEmpty()`).
  - Lever une `IllegalArgumentException` avec un message clair.

- [ ] **Phase 4 : Classe `GestionCours`**
  - Ajouter un cours.
  - Afficher tous les cours.
  - Rechercher par enseignant (`equalsIgnoreCase()`).
  - Supprimer un cours par son numéro.

- [ ] **Phase 5 : Menu console (`Main`)**
  - Afficher le menu en boucle jusqu’au choix « Quitter ».
  - Lire chaque saisie avec `nextLine()`.
  - Convertir les nombres avec `Integer.parseInt()`.
  - Traiter `NumberFormatException` et `IllegalArgumentException` avec `try … catch`.

- [ ] **Phase 6 : Tests et finalisation**
  - Exécuter les dix tests ci-dessus.
  - Corriger les anomalies et commenter le code.
  - Préparer la démonstration.

---

## Améliorations facultatives

À réaliser seulement une fois les fonctionnalités demandées terminées :

- Sauvegarder les cours dans un fichier texte et les recharger au démarrage.
- Empêcher l’ajout d’un même cours deux fois pour le même enseignant.
- Ajouter une interface graphique avec Swing.
