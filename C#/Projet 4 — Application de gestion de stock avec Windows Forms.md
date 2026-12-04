---
title: Projet 4 — Application de gestion de stock avec Windows Forms

---

# Projet 4 — Application de gestion de stock avec Windows Forms

## 1. Présentation du projet

Ce projet consiste à transformer l'application de gestion de stock développée précédemment en une application graphique Windows Forms avec C#.

L'objectif est de rendre l'utilisation du programme plus simple et intuitive grâce à une interface graphique.

## 2. Objectifs

- Créer une interface graphique avec Windows Forms.
- Afficher les produits dans un tableau.
- Ajouter de nouveaux produits.
- Modifier les informations des produits.
- Supprimer des produits.
- Sauvegarder les données dans un fichier JSON.
- Charger automatiquement les données au démarrage.

## 3. Technologies utilisées

- **Langage :** C#
- **Environnement :** Visual Studio Code
- **Framework :** .NET 10
- **Interface graphique :** Windows Forms
- **Stockage :** JSON

## 4. Interface graphique

L'application possède une fenêtre principale intitulée « Gestion du stock ».

Elle contient :
- Un titre.
- Un tableau affichant les produits.
- Un bouton Ajouter.
- Un bouton Modifier.
- Un bouton Supprimer.

![2026-12-04_09h31_27](https://hackmd.io/_uploads/BJFmjglgXg.png)

## 5. Fonctionnalités

### 5.1 Ajouter un produit

Le bouton Ajouter ouvre un formulaire permettant de saisir :
- Le nom du produit.
- Son prix.
- Sa quantité.

Après validation, le produit est ajouté au stock et enregistré dans le fichier JSON.

![2026-12-04_09h31_42](https://hackmd.io/_uploads/SyZEjgge7e.png)

### 5.2 Modifier un produit

Le bouton Modifier permet de sélectionner un produit et de modifier ses informations.

Les modifications sont ensuite enregistrées automatiquement.

![2026-12-04_09h32_05](https://hackmd.io/_uploads/ByMSsgglmg.png)

### 5.3 Supprimer un produit

Le bouton Supprimer permet de retirer un produit du stock.

Une demande de confirmation apparaît avant la suppression.

![2026-12-04_09h32_17](https://hackmd.io/_uploads/rJ5BseglQl.png)

### 5.4 Sauvegarde des données

Les données sont sauvegardées dans un fichier nommé `stock.json`.

Le programme utilise la sérialisation JSON pour enregistrer les produits et la désérialisation pour les récupérer au démarrage.

![2026-12-04_09h32_50](https://hackmd.io/_uploads/HknKjxxlmx.png)

## 6. Tests réalisés

| Test | Résultat |
|---|---|
| Ajouter un produit | Réussi |
| Modifier un produit | Réussi |
| Supprimer un produit | Réussi |
| Sauvegarder les données | Réussi |
| Recharger les données après fermeture | Réussi |
| Vérifier les identifiants après suppression | Réussi |
| Compiler le projet | Réussi |

![2026-12-04_09h33_06](https://hackmd.io/_uploads/SyIjseeeQe.png)

## 7. Retour d'utilisation

La réalisation de ce projet m'a permis de découvrir Windows Forms et de créer ma première application graphique en C#.

J'ai appris à utiliser des formulaires, des boutons et un tableau pour gérer les produits.

J'ai également réutilisé les fonctionnalités développées dans le projet précédent, notamment la gestion des produits et la sauvegarde JSON.

La principale difficulté a été de connecter correctement l'interface graphique à la logique de gestion du stock.

Au final, l'application fonctionne correctement et permet de gérer les produits de manière simple.

## 8. Conclusion

Ce projet m'a permis d'améliorer mes compétences en programmation C# et de découvrir la création d'interfaces graphiques avec Windows Forms.

L'application permet maintenant de gérer un stock avec une interface plus intuitive tout en conservant les données grâce au fichier JSON.
