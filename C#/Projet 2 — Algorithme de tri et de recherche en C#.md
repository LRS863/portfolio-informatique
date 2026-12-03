---
title: Projet 2 — Algorithme de tri et de recherche en C#

---

# Projet 2 — Algorithme de tri et de recherche en C#

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications  
**Classe :** E1A · **Niveau :** Débutant · **Durée :** 1 semaine (PPE)

## Objectif

Trier une liste de clients et y rechercher un client. Pour comprendre les algorithmes, le tri par insertion et la recherche linéaire sont écrits manuellement, puis comparés aux méthodes natives de C#.

## Jeu de données

Le programme génère **500 clients fictifs** avec un identifiant, un nom, un prénom et un e-mail. La génération va de l’identifiant 500 à 1 : la liste commence donc à l’envers par rapport au tri demandé. Les noms sont de la forme `Nom001`, `Nom002`, etc. Les données sont créées par le programme et ne correspondent à personne de réel.

## Code source

Le modèle `Client` est dans `AtelierTriClients.cs` :

```csharp
public class Client
{
    public int Id { get; set; }
    public string Nom { get; set; } = "";
    public string Prenom { get; set; } = "";
    public string Email { get; set; } = "";
}
```

Dans `Program.cs`, le tri manuel par insertion prend les clients un par un. Il décale vers la droite les noms qui doivent venir après, puis insère le client à la bonne place :

```csharp
for (int i = 1; i < clients.Count; i++)
{
    Client element = clients[i];
    int j = i - 1;

    while (j >= 0 && string.Compare(clients[j].Nom, element.Nom) > 0)
    {
        clients[j + 1] = clients[j];
        j--;
    }

    clients[j + 1] = element;
}
```

Le tableau `tableauNatif` est une copie des mêmes clients faite avant le tri manuel. Il sert à comparer le résultat avec `Array.Sort` :

```csharp
Array.Sort(tableauNatif, (a, b) => string.Compare(a.Nom, b.Nom));
```

La recherche manuelle examine les clients un par un et s’arrête quand elle trouve l’identifiant demandé. La version native utilise `List.Find` :

```csharp
foreach (Client client in clients)
{
    if (client.Id == idRecherche)
    {
        resultat = client;
        break;
    }
}

Client? resultatNatif = clients.Find(client => client.Id == idRecherche);
```

![2026-12-02_09h46_33](https://hackmd.io/_uploads/HJRm286JXe.png)

![2026-12-02_09h46_52](https://hackmd.io/_uploads/HJIN3UpJQl.png)

## Mesures

Les durées sont mesurées avec `Stopwatch`. Le tri et la recherche sont chronométrés séparément ; l’affichage des clients n’est pas inclus dans ces mesures. La recherche porte sur le client 500, placé à la fin de la liste triée.

Résultats d’une exécution sur 500 clients :

| Opération | Méthode | Temps mesuré |
|---|---|---:|
| Tri | Tri par insertion manuel | 12,3253 ms |
| Tri | `Array.Sort` | 0,3702 ms |
| Recherche de l’identifiant 500 | Recherche linéaire manuelle | 0,0158 ms |
| Recherche de l’identifiant 500 | `List.Find` | 0,0808 ms |

![2026-12-02_09h47_17](https://hackmd.io/_uploads/SJ5H3Ip17g.png)

Sur cette exécution, `Array.Sort` a trié la liste environ **33 fois plus vite** que le tri par insertion. Les deux tris affichent le même ordre. Pour la recherche, `List.Find` a été plus lent lors de cette mesure. Les durées de recherche sont très courtes et viennent d’une seule exécution : elles peuvent varier, donc ce résultat ne prouve pas que la recherche manuelle est toujours plus rapide.

## Complexités

`n` représente le nombre de clients.

| Méthode | Meilleur cas | Cas moyen | Pire cas | Mémoire supplémentaire |
|---|---:|---:|---:|---:|
| Tri par insertion | O(n) | O(n²) | O(n²) | O(1) |
| `Array.Sort` | O(n log n) | O(n log n) | O(n log n) | Dépend de l’implémentation |
| Recherche manuelle | O(1) | O(n) | O(n) | O(1) |
| `List.Find` | O(1) | O(n) | O(n) | O(1) |

Le tri par insertion est rapide lorsque les éléments sont déjà dans le bon ordre. Dans le cas général, et surtout quand la liste est à l’envers comme ici, il doit déplacer beaucoup d’éléments : son temps augmente comme O(n²). `Array.Sort` utilise un tri de bibliothèque plus efficace, en O(n log n).

Les deux recherches ont une complexité en O(n), car elles peuvent devoir examiner toute la liste. Le fait que `List.Find` soit une méthode native ne change pas cette complexité.

## Conclusion

Ce projet montre comment fonctionnent un tri par insertion et une recherche linéaire. Sur les 500 clients générés à l’envers, `Array.Sort` est nettement plus rapide que le tri manuel. Les recherches manuelle et native trouvent le même client ; leur comparaison de temps doit être interprétée avec prudence, car les durées mesurées sont très petites.
