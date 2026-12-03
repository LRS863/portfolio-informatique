---
title: ' Projet 1 — Application de gestion d''une bibliothèque'

---

# Projet 1 — Application de gestion d'une bibliothèque

**Matière :** Informatique  
**Classe :** E1A  
**Langage :** C#  
**Environnement :** Visual Studio Code  
**Framework :** .NET 11

---

# 1. Présentation du projet

Dans le cadre de ce projet, j'ai développé une application console en C# permettant de gérer une petite bibliothèque.

L'application permet de gérer les livres, les membres et les emprunts.

L'objectif était de mettre en pratique les bases de la programmation orientée objet, notamment la création de classes, les propriétés, les constructeurs, les listes et les méthodes.

# 2. Objectifs

Les principaux objectifs de ce projet étaient :

- Créer et organiser plusieurs classes en C#.
- Ajouter et afficher des livres.
- Gérer les membres de la bibliothèque.
- Permettre l'emprunt d'un livre.
- Permettre le retour d'un livre.
- Empêcher les emprunts incorrects.
- Vérifier le fonctionnement du programme avec des tests manuels.

# 3. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| C# | Langage de programmation |
| .NET 11 | Environnement d'exécution |
| Visual Studio Code | Écriture et gestion du code |
| Terminal | Exécution du programme |
| Markdown / HackMD | Documentation du projet |

# 4. Structure du projet

Le projet est organisé en plusieurs fichiers :

| Fichier | Rôle |
|---|---|
| `Program.cs` | Menu principal et interactions avec l'utilisateur |
| `Livre.cs` | Définition d'un livre |
| `Membre.cs` | Définition d'un membre |
| `Emprunt.cs` | Gestion des informations d'un emprunt |
| `Bibliotheque.cs` | Gestion des livres, membres et emprunts |
| `Bibliotheque.csproj` | Configuration du projet .NET |

**Capture d'écran :** Structure des fichiers dans Visual Studio Code.

![2026-11-30_09h08_07](https://hackmd.io/_uploads/Hkc9G39Jmx.png)

# 5. Organisation des classes

Le programme utilise quatre classes principales.

## 5.1 Classe Livre

Cette classe représente un livre de la bibliothèque.

Elle contient les propriétés suivantes :

- `Id` : identifiant du livre.
- `Titre` : titre du livre.
- `Auteur` : nom de l'auteur.
- `EstEmprunte` : indique si le livre est emprunté ou disponible.

Lorsqu'un livre est créé, il est disponible par défaut.

## 5.2 Classe Membre

Cette classe représente une personne inscrite à la bibliothèque.

Elle contient :

- `Id` : identifiant du membre.
- `Nom` : nom du membre.

## 5.3 Classe Emprunt

Cette classe représente un emprunt effectué par un membre.

Elle contient :

- `Livre` : livre concerné.
- `Membre` : personne qui emprunte le livre.
- `DateEmprunt` : date de l'emprunt.
- `DateRetour` : date du retour, qui reste vide tant que le livre n'est pas rendu.

## 5.4 Classe Bibliotheque

C'est la classe principale qui gère les fonctionnalités de la bibliothèque.

Elle contient trois listes :

- `Livres` : liste des livres.
- `Membres` : liste des membres.
- `Emprunts` : liste des emprunts.

Elle possède également plusieurs méthodes :

| Méthode | Fonction |
|---|---|
| `AjouterLivre()` | Ajoute un livre |
| `AfficherLivres()` | Affiche tous les livres |
| `EmprunterLivre()` | Enregistre un emprunt |
| `RetournerLivre()` | Enregistre le retour d'un livre |

# 6. Diagramme de classes

Le diagramme suivant représente les différentes classes et leurs relations.

```mermaid
classDiagram
    class Livre {
        +int Id
        +string Titre
        +string Auteur
        +bool EstEmprunte
    }

    class Membre {
        +int Id
        +string Nom
    }

    class Emprunt {
        +Livre Livre
        +Membre Membre
        +DateTime DateEmprunt
        +DateTime DateRetour
    }

    class Bibliotheque {
        +List~Livre~ Livres
        +List~Membre~ Membres
        +List~Emprunt~ Emprunts
        +AjouterLivre(Livre livre)
        +AfficherLivres()
        +EmprunterLivre(int idLivre, int idMembre)
        +RetournerLivre(int idLivre)
    }

    Bibliotheque "1" o-- "*" Livre
    Bibliotheque "1" o-- "*" Membre
    Bibliotheque "1" o-- "*" Emprunt
    Emprunt "*" --> "1" Livre
    Emprunt "*" --> "1" Membre
```

# 7. Fonctionnement de l'application

Au démarrage, l'application affiche un menu principal avec six possibilités :

1. Afficher les livres.
2. Ajouter un livre.
3. Emprunter un livre.
4. Retourner un livre.
5. Afficher les membres.
6. Quitter le programme.

Deux membres sont ajoutés au démarrage :

- Lucas (ID 1)
- Thomas (ID 2)

Trois livres sont également présents au démarrage :

- Harry Potter — J.K. Rowling
- Le Petit Prince — Antoine de Saint-Exupéry
- 1984 — George Orwell

## 7.1 Menu principal

Le menu permet à l'utilisateur de choisir la fonctionnalité qu'il souhaite utiliser.

![2026-11-30_09h19_14](https://hackmd.io/_uploads/ryooGhqk7g.png)

## 7.2 Affichage des livres

L'utilisateur peut afficher tous les livres présents dans la bibliothèque.

Pour chaque livre, le programme affiche son identifiant, son titre, son auteur et son état.

![2026-11-30_09h08_50](https://hackmd.io/_uploads/BkFhznqk7x.png)

## 7.3 Ajout d'un livre

L'utilisateur peut ajouter un nouveau livre en indiquant son titre et son auteur.

Le programme vérifie que les informations sont valides et que l'identifiant n'est pas déjà utilisé.

Un nouvel identifiant est attribué automatiquement.

![2026-11-30_09h10_07](https://hackmd.io/_uploads/SJ26f35yXg.png)

## 7.4 Emprunt d'un livre

Pour emprunter un livre, l'utilisateur doit indiquer l'identifiant du livre et celui du membre.

Le programme vérifie que le livre et le membre existent et que le livre n'est pas déjà emprunté.

Si toutes les conditions sont respectées, l'emprunt est enregistré.

![2026-11-30_09h14_10](https://hackmd.io/_uploads/Syck7n5k7g.png)

## 7.5 Retour d'un livre

L'utilisateur peut rendre un livre en indiquant son identifiant.

Le programme recherche l'emprunt actif, enregistre la date du retour et rend le livre disponible.

![2026-11-30_09h15_08](https://hackmd.io/_uploads/HyLgX3ck7e.png)

# 8. Tests manuels

Plusieurs tests ont été réalisés afin de vérifier le bon fonctionnement de l'application.

| N° | Test | Résultat attendu | Résultat obtenu |
|---|---|---|---|
| 1 | Afficher les livres | Les livres s'affichent correctement | Réussi |
| 2 | Ajouter un livre | Le livre est ajouté | Réussi |
| 3 | Emprunter un livre disponible | L'emprunt est accepté | Réussi |
| 4 | Emprunter un livre déjà emprunté | L'emprunt est refusé | Réussi |
| 5 | Retourner un livre | Le livre redevient disponible | Réussi |
| 6 | Retourner un livre déjà rendu | Le retour est refusé | Réussi |

## Exemples de tests

**Test 1 : Emprunt d'un livre déjà emprunté**

Le programme affiche un message indiquant que le livre est déjà emprunté.

![2026-11-30_09h14_34](https://hackmd.io/_uploads/ByubX3517e.png)

**Test 2 : Retour d'un livre déjà rendu**

Le programme indique qu'aucun emprunt actif n'a été trouvé.

![2026-11-30_09h26_47](https://hackmd.io/_uploads/Sy2BXncyXl.png)

# 9. Difficultés rencontrées

Pendant le développement, plusieurs éléments ont demandé de l'attention :

- Comprendre comment organiser le programme avec plusieurs classes.
- Utiliser les listes pour stocker les livres, les membres et les emprunts.
- Relier un emprunt à un livre et à un membre.
- Vérifier les identifiants saisis par l'utilisateur.
- Empêcher les emprunts et les retours incorrects.
- Gérer correctement les saisies dans la console.

Ces différentes étapes m'ont permis de mieux comprendre le fonctionnement de la programmation orientée objet en C#.

# 10. Conclusion

Ce projet m'a permis de développer une application de gestion de bibliothèque en utilisant C# et .NET.

J'ai appris à créer plusieurs classes, à utiliser des listes, à organiser les données et à créer des méthodes pour gérer différentes fonctionnalités.

Les tests manuels ont permis de vérifier les principales fonctionnalités de l'application.

Ce projet m'a permis de mettre en pratique les bases de la programmation orientée objet et d'améliorer mes compétences en développement informatique.