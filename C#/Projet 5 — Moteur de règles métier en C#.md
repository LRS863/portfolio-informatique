---
title: Projet 5 — Moteur de règles métier en C#

---

# Projet 5 — Moteur de règles métier en C#

**Cours :** Algorithmique orientée C#  
**Classe :** E1A  
**Niveau :** Avancé  
**Durée :** 1 semaine

---

## 1. Présentation du projet

L'objectif de ce projet est de développer un moteur de règles métier en C# permettant d'automatiser certaines décisions d'une entreprise.

Le cas choisi est la gestion automatique des remises accordées aux clients selon plusieurs conditions.

Le moteur analyse les informations d'une commande et détermine quelles remises peuvent être appliquées.

## 2. Objectifs

- Concevoir une architecture flexible pour les règles métier.
- Développer un moteur capable d'évaluer plusieurs règles.
- Tester le fonctionnement avec différents clients.
- Permettre l'ajout de nouvelles règles sans modifier le moteur existant.

## 3. Organisation du projet

Le projet est organisé de la manière suivante :

```text
Projet5/
│
├── Models/
│   └── Commande.cs
│
├── Regles/
│   ├── IRegle.cs
│   ├── RegleFidelite.cs
│   ├── RegleMontant.cs
│   ├── RegleVIP.cs
│   └── RegleGrosseCommande.cs
│
├── Moteur/
│   └── MoteurRegles.cs
│
├── Tests/
│   └── Tests.cs
│
├── Program.cs
└── Projet5.csproj
```

![2026-12-07_09h01_18](https://hackmd.io/_uploads/ByrdFyElQx.png)

## 4. Fonctionnement des classes

### 4.1 Commande.cs

Cette classe représente une commande et contient les informations nécessaires à l'évaluation des règles :

- Nom du client
- Montant de la commande
- Statut de fidélité
- Statut VIP

### 4.2 IRegle.cs

Cette interface définit une structure commune à toutes les règles.

Elle contient trois éléments :

- Nom : nom de la règle.
- PourcentageRemise : pourcentage de réduction.
- EstApplicable() : vérifie si la règle peut être appliquée.

Grâce à cette interface, toutes les règles peuvent être utilisées par le même moteur.

### 4.3 Les règles métier

Quatre règles ont été développées :

| Règle | Condition | Remise |
|---|---|---:|
| Fidélité | Client fidèle | 10 % |
| Montant | Commande ≥ 500 CHF | 5 % |
| VIP | Client VIP | 15 % |
| Grosse commande | Commande ≥ 1 000 CHF | 8 % |

Les remises sont cumulables et calculées sur le montant initial.

![2026-12-07_09h01_59](https://hackmd.io/_uploads/HyGFK1NeQx.png)

### 4.4 MoteurRegles.cs

Le moteur constitue le cœur de l'application.

Il possède deux méthodes principales :

- `CalculerRemise()` : parcourt les règles, vérifie leurs conditions et additionne les remises applicables.
- `CalculerPrixFinal()` : calcule le montant final après réduction.

Le moteur utilise l'interface `IRegle` pour traiter toutes les règles de manière identique.

Il vérifie également les valeurs nulles et limite la remise totale à 100 %.

![2026-12-07_09h02_25](https://hackmd.io/_uploads/Hk3YYkVeml.png)

## 5. Tests réalisés

Sept scénarios ont été testés :

| Client | Montant | Fidèle | VIP | Remise | Prix final |
|---|---:|---|---|---:|---:|
| Client 1 | 600 CHF | Oui | Oui | 30 % | 420 CHF |
| Client 2 | 300 CHF | Oui | Non | 10 % | 270 CHF |
| Client 3 | 800 CHF | Non | Oui | 20 % | 640 CHF |
| Client 4 | 200 CHF | Non | Non | 0 % | 200 CHF |
| Client 5 | 1 200 CHF | Non | Non | 13 % | 1 044 CHF |
| Client 6 | 1 000 CHF | Oui | Oui | 38 % | 620 CHF |
| Client 7 | 0 CHF | Non | Non | 0 % | 0 CHF |

**Résultat : 7 tests réussis sur 7.**

Les tests couvrent les remises cumulées, les différentes conditions et les commandes sans remise.

![2026-12-07_09h03_56](https://hackmd.io/_uploads/BkFiYyVxXg.png)

## 6. Extensibilité du moteur

L'un des objectifs principaux était de pouvoir ajouter une nouvelle règle facilement.

Pour le démontrer, une quatrième règle appelée `RegleGrosseCommande` a été créée.

Elle accorde une remise supplémentaire de 8 % lorsque le montant de la commande atteint 1 000 CHF.

Pour ajouter cette règle, il a suffi de :

1. Créer une nouvelle classe.
2. Implémenter l'interface `IRegle`.
3. Définir la condition d'application.
4. Ajouter la règle dans la liste utilisée par le programme.

Le fichier `MoteurRegles.cs` n'a pas eu besoin d'être modifié.

Cela démontre que le moteur est extensible et que les règles sont indépendantes les unes des autres.

![2026-12-07_09h05_37](https://hackmd.io/_uploads/H1Int1NxQl.png)

## 7. Gestion des erreurs et sécurité

Quelques vérifications ont été ajoutées :

- Vérification de la liste des règles.
- Vérification de la commande.
- Ignorer les règles nulles.
- Limiter la remise totale à 100 %.

Ces vérifications permettent de rendre le programme plus robuste.

## 8. Conclusion

Ce projet m'a permis de développer un moteur de règles métier en C# avec une architecture organisée et extensible.

J'ai appris à utiliser les interfaces pour rendre plusieurs classes compatibles avec un même système.

J'ai également appris à séparer les responsabilités entre les différentes classes et à tester plusieurs scénarios.

L'ajout d'une nouvelle règle sans modification du moteur démontre la flexibilité de la solution développée.

**Bilan :** le moteur fonctionne correctement et les sept scénarios de test ont été réussis.