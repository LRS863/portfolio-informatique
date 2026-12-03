---
title: Projet 3 — Application de gestion de stock en C#

---

# Projet 3 — Application de gestion de stock en C#

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications  
**Classe :** E1A  
**Niveau :** Intermédiaire  
**Technologie :** C# / .NET  
**Format de sauvegarde :** JSON

---

# 1. Présentation du projet

## 1.1 Contexte

Le projet consiste à développer une application console en C# permettant à un petit commerce de gérer ses produits et les quantités disponibles en stock.

L'application doit permettre d'ajouter, consulter, rechercher, modifier et supprimer des produits.

Elle doit également pouvoir sauvegarder les informations dans un fichier afin de conserver les données après la fermeture du programme.

## 1.2 Objectifs

Les objectifs de ce projet sont :

- Concevoir une classe Produit.
- Développer une classe Stock.
- Implémenter les opérations CRUD.
- Ajouter un système de sauvegarde dans un fichier JSON.
- Charger automatiquement les données au démarrage.
- Tester la persistance des données après redémarrage.

# 2. Environnement de développement

Les outils utilisés pour réaliser ce projet :

| Outil | Utilisation |
|---|---|
| Visual Studio Code | Édition du code |
| C# | Langage de programmation |
| .NET | Compilation et exécution |
| JSON | Sauvegarde des données |
| PowerShell | Exécution des commandes |

# 3. Organisation du projet

Le projet est organisé en plusieurs fichiers afin de séparer les différentes responsabilités.

```text
PPE3/
│
├── Program.cs
├── Produit.cs
├── Stock.cs
├── GestionStock.csproj
└── stock.json
```

**Description des fichiers :**

- `Program.cs` : contient le menu principal et les interactions avec l'utilisateur.
- `Produit.cs` : définit les propriétés d'un produit.
- `Stock.cs` : contient les méthodes de gestion du stock et de sauvegarde.
- `GestionStock.csproj` : contient la configuration du projet .NET.
- `stock.json` : contient les données sauvegardées.

![2026-12-03_09h04_57](https://hackmd.io/_uploads/SypoGi0JQx.png)
# 4. Développement de l'application

## 4.1 Classe Produit

La classe Produit représente un article présent dans le stock.

Elle contient quatre propriétés :

| Propriété | Type | Description |
|---|---|---|
| Id | int | Identifiant du produit |
| Nom | string | Nom du produit |
| Prix | decimal | Prix du produit |
| Quantite | int | Quantité disponible |

Un constructeur permet d'initialiser les informations lors de la création d'un produit.

![2026-12-03_09h05_47](https://hackmd.io/_uploads/SkCRMsRJ7l.png)

## 4.2 Classe Stock

La classe Stock permet de gérer la liste des produits.

Elle utilise une `List<Produit>` pour stocker plusieurs produits.

Les principales méthodes développées sont :

| Méthode | Fonction |
|---|---|
| AjouterProduit() | Ajoute un produit |
| AfficherProduits() | Affiche tous les produits |
| RechercherProduit() | Recherche un produit par son identifiant |
| ModifierProduit() | Modifie les informations d'un produit |
| SupprimerProduit() | Supprime un produit |
| RetirerStock() | Diminue la quantité disponible |
| Sauvegarder() | Enregistre les données |
| Charger() | Récupère les données enregistrées |

![2026-12-03_09h00_06](https://hackmd.io/_uploads/B1xGQsAkXe.png)
![2026-12-03_09h00_15](https://hackmd.io/_uploads/SJNfQj0kmg.png)
![2026-12-03_09h00_18](https://hackmd.io/_uploads/By8fXiAJQl.png)

## 4.3 Menu principal

Le fichier Program.cs permet à l'utilisateur d'accéder aux différentes fonctionnalités de l'application.

Le menu contient les options suivantes :

```text
================================
        GESTION DE STOCK
================================

1. Ajouter un produit
2. Afficher les produits
3. Rechercher un produit
4. Modifier un produit
5. Supprimer un produit
6. Retirer du stock
7. Sauvegarder
0. Quitter
```

L'utilisateur choisit une opération en entrant le numéro correspondant.

Le programme utilise une boucle `while` pour maintenir le menu actif et une structure `switch` pour traiter les choix.

![2026-12-03_09h00_45](https://hackmd.io/_uploads/BkJVXsA17g.png)

# 5. Sauvegarde et persistance des données

## 5.1 Pourquoi utiliser JSON ?

Le format JSON permet de sauvegarder les informations des produits dans un fichier texte structuré.

Il est facile à lire et permet de conserver les données même après la fermeture du programme.

La bibliothèque `System.Text.Json` est utilisée pour convertir les objets C# en JSON et inversement.

## 5.2 Fonctionnement de la sauvegarde

La méthode `Sauvegarder()` effectue les opérations suivantes :

1. Convertit la liste des produits en JSON.
2. Formate le contenu pour faciliter sa lecture.
3. Écrit les données dans le fichier `stock.json`.

La méthode `File.WriteAllText()` permet d'écrire les données dans le fichier.

## 5.3 Fonctionnement du chargement

La méthode `Charger()` est appelée au démarrage de l'application.

Elle vérifie si le fichier `stock.json` existe.

S'il existe, son contenu est lu et converti en liste de produits.

Si le fichier n'existe pas, une nouvelle liste vide est conservée.

## 5.4 Exemple du fichier JSON

Voici un exemple de contenu du fichier `stock.json` :

```json
[
  {
    "Id": 1,
    "Nom": "Clavier",
    "Prix": 49.90,
    "Quantite": 15
  }
]
```

Cet exemple montre comment les informations d'un produit sont enregistrées.

![2026-12-03_09h02_25](https://hackmd.io/_uploads/HyacXs0k7x.png)

# 6. Tests de fonctionnement

Plusieurs tests permettent de vérifier que les fonctionnalités principales fonctionnent correctement.

## 6.1 Test d'ajout

Un produit de test a été ajouté avec les informations suivantes :

| Champ | Valeur |
|---|---|
| ID | 1 |
| Nom | Clavier |
| Prix | 49.90 CHF |
| Quantité | 15 |

Résultat attendu : le produit est ajouté au stock.

![2026-12-03_09h01_29](https://hackmd.io/_uploads/S1GnQj0yml.png)

## 6.2 Test de consultation

L'affichage du stock permet de vérifier que le produit ajouté apparaît correctement avec ses informations.

Résultat attendu : le clavier apparaît dans la liste des produits.

## 6.3 Tests des opérations CRUD

Les opérations CRUD correspondent à :

- Create : ajouter un produit.
- Read : consulter ou rechercher un produit.
- Update : modifier un produit.
- Delete : supprimer un produit.

Ces opérations constituent les fonctionnalités principales de gestion des produits.

## 6.4 Test du retrait de stock

Le retrait permet de diminuer la quantité disponible d'un produit.

Le programme vérifie notamment que la quantité demandée ne dépasse pas le stock disponible.

## 6.5 Test de sauvegarde

La sauvegarde permet d'enregistrer les informations dans le fichier `stock.json`.

Le fichier est créé automatiquement lors de la première sauvegarde.

# 7. Preuve de persistance

L'objectif de ce test est de vérifier que les informations restent disponibles après la fermeture et le redémarrage du programme.

### Étape 1 : Avant le redémarrage

![2026-12-03_09h02_59](https://hackmd.io/_uploads/BySS4iRymg.png)

### Étape 2 : Fermeture du programme

L'application est fermée après la sauvegarde.

### Étape 3 : Redémarrage

Le programme est relancé avec la commande :

```powershell
dotnet run
```

La méthode `Charger()` récupère automatiquement les informations enregistrées.

### Étape 4 : Vérification

Le produit précédemment enregistré est toujours présent dans le stock.

![2026-12-03_09h02_59](https://hackmd.io/_uploads/BkdLEoRkQx.png)

**Résultat :** les données sont conservées grâce à la sauvegarde JSON.

# 8. Difficultés rencontrées

Pendant le développement, quelques problèmes ont été rencontrés.

### 8.1 Erreur de compilation

Une erreur est apparue à cause de deux fichiers contenant des instructions de niveau supérieur.

La solution a été d'exécuter le projet depuis le bon dossier.

### 8.2 Configuration du projet

Le fichier `.csproj` était vide et ne pouvait pas être chargé correctement.

Il a fallu ajouter la configuration nécessaire pour permettre la compilation.

### 8.3 Format des nombres décimaux

Une erreur est apparue lors de la saisie du prix avec un point comme séparateur décimal.

Le problème venait du format numérique utilisé par le système.

La saisie a été adaptée pour accepter le point et la virgule.

# 9. Bilan du projet

Ce projet m'a permis de développer une application de gestion de stock en C# en utilisant plusieurs notions de programmation orientée objet.

J'ai notamment appris à :

- Créer et utiliser plusieurs classes.
- Manipuler des listes d'objets.
- Développer des méthodes pour gérer des données.
- Utiliser des structures conditionnelles et des boucles.
- Lire et écrire dans un fichier JSON.
- Charger automatiquement des données au démarrage.
- Tester la persistance des informations.

Ce projet m'a permis de mieux comprendre comment développer une application capable de gérer et conserver des données.

# 10. Conclusion

L'application de gestion de stock permet de réaliser les principales opérations nécessaires au suivi des produits d'un petit commerce.

Grâce au fichier JSON, les données peuvent être conservées après la fermeture du programme et récupérées lors de son prochain lancement.

Les objectifs principaux du projet ont ainsi été travaillés à travers la conception, le développement, la sauvegarde et les tests de l'application.
