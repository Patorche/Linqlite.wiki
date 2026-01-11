Linqlite repose sur une architecture simple, modulaire et lisible.

L’objectif :

> transformer une requête LINQ en SQL SQLite propre, l’exécuter, hydrater les objets, suivre leurs modifications, et gérer automatiquement le schéma.


## Provider SQLite
```LinqliteProvider``` est le coeur de Linqlite.

Responsabilités :
* gérer la connexion SQLite
* Enregistrer les types d’entités via Table<T>()
* exposer les sources LINQ (TableLite<T>)
* orchestrer l’exécution des requêtes
* déléguer la gestion du schéma
* gérer le tracking d’entités (voir plus bas)

Le provider reste volontairement mince : il ne fait que coordonner.

## ```TableLite<T>``` — la source LINQ
```TableLite<T>``` implémente ```IQueryable<T>```.

Elle sert à :
* capturer les expressions LINQ
* stocker le contexte d’exécution
* déclencher la traduction LINQ → SQL
* retourner les résultats hydratés
* enregistrer les entités retournées pour le tracking

Exemple :

```csharp
var photos = provider.Table<Photo>();
var recent = photos.Where(p => p.DateTaken >= date).ToList();
```

### Analyse LINQ (Expression Visitors)
Linqlite analyse l’expression LINQ via un visitor dédié.

Il traduit :
* ```Where```
* ```Select```
* ```OrderBy ```/ ```ThenBy```
* ```Skip ```/ ```Take```
* ```Count```, ```Any```, ```First```, ```Single```, etc.

Chaque nœud LINQ est converti en un élément d’un **arbre SQL**.

### L’arbre SQL — représentation intermédiaire
L’arbre SQL est une structure interne qui représente la requête de manière typée et indépendante du SQL texte.

Exemples de nœuds :

```SqlSelect```

```SqlFrom```

```SqlWhere```

```SqlOrderBy```

```SqlColumn```

```SqlParameter```


Objectifs :

* séparer la logique LINQ de la génération SQL
* faciliter le débogage
* permettre des évolutions futures sans casser le reste

### Générateur SQL
À partir de l’arbre SQL, Linqlite génère un SQL SQLite propre et déterministe.

Exemple :

```sql
SELECT Id, Name, DateTaken
FROM Photo
WHERE DateTaken >= @p0
ORDER BY DateTaken DESC
```
Le générateur gère :
* les paramètres (```@p0```, ``@p1``, …)
* les types SQLite
* les limitations spécifiques à SQLite

### Exécution & Hydratation
Une fois le SQL généré :

### Exécute la commande
### Lit les résultats
### Hydrate les objets C#
### Enregistre les entités hydratées et suit leurs modifications pour mises à jour automatique (désactivable)

Hydratation :
* mapping colonne → propriété
* conversion des types
* gestion des NULL
* valeurs par défaut

### Tracking d’entités
Linqlite suit automatiquement les entités retournées par les requêtes si le mode de tracking est activé sur la Table. Il est activé par défaut. 

Objectifs :
* détecter les modifications
* générer des UPDATE ciblés sans que l'applicatif n'est à s'en préoccuper. 

permettre un workflow naturel :

```csharp
var photo = photos.First(p => p.Id == 42);
photo.FlashEnabled = true; // Un UPDATE est déclenché
```
### Gestion automatique du schéma
Linqlite gère :
* ```CREATE TABLE IF NOT EXISTS```
* ```ALTER TABLE ADD COLUMN``` pour les colonnes manquantes
* mapping C# → SQLite
* ```NOT NULL``` + ```DEFAULT ```pour les types non nullables

colonnes nullable pour les types nullable

Le schéma évolue automatiquement en fonction du modèle C#.

Pas de scripts de migration.
Pas de versioning.
Pas de dette technique.

### Extensibilité
L’architecture permet d’ajouter facilement :
* de nouveaux opérateurs LINQ
* de nouveaux types C# → SQLite
* des attributs (```[Ignore]```, ```[Default]```, etc.)
* des conventions de nommage
* des optimisations SQL

### Résultat
Tu obtiens un provider :
* simple
* propre
* modulaire
* auto‑évolutif
* avec tracking d’entités
* adapté à SQLite
* facile à utiliser et à maintenir

