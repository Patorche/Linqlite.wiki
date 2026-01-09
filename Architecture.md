Linqlite repose sur une architecture simple, modulaire et lisible.
Chaque composant a une responsabilité claire, ce qui rend le système facile à comprendre, à maintenir et à étendre.

L’objectif :

> transformer une requête LINQ en SQL SQLite propre, l’exécuter, hydrater les objets, suivre leurs modifications, et gérer automatiquement le schéma.


## Provider SQLite
```LinqSqliteProvider``` est le coeur de Linqlite.

Responsabilités :
* gérer la connexion SQLite
* Enregistrer les types d’entités via Table<T>()
* exposer les sources LINQ (TableLite<T>)
* orchestrer l’exécution des requêtes
* déléguer la gestion du schéma
* gérer le tracking d’entités (voir plus bas)

Le provider reste volontairement mince : il coordonne, il ne fait pas tout.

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
var recent = photos.Where(p => p.DateTaken >= cutoff).ToList();
```

### Analyse LINQ (Expression Visitors)
Linqlite analyse l’expression LINQ via un visitor dédié.

Il traduit :
* ```Where```
* ```Select```
* ```OrderBy ```/ ```ThenBy```
* ```Skip ```/ ```Take```
* ```Count```, ```Any```, ```First```, ```Single```, etc.

Chaque nœud LINQ est converti en un élément d’un **SQL Tree**.

### SQL Tree — représentation intermédiaire
Le SQL Tree est une structure interne qui représente la requête de manière typée et indépendante du SQL texte.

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
À partir du SQL Tree, Linqlite génère un SQL SQLite propre et déterministe.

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
### Enregistre les entités hydratées dans le tracker

Hydratation :
* mapping colonne → propriété
* conversion des types
* gestion des NULL
* valeurs par défaut

### Tracking d’entités
Linqlite suit automatiquement les entités retournées par les requêtes.

Objectifs :
* détecter les modifications
* générer des UPDATE ciblés
* éviter les UPDATE inutiles

permettre un workflow naturel :

```csharp
var photo = photos.First(p => p.Id == 42);
photo.FlashEnabled = true; // Un UPDATE est déclenché
```
Le tracking repose sur :
* un dictionnaire interne d’entités suivies
* une génération SQL ciblée (```UPDATE Photo SET FlashEnabled = 1 WHERE Id = 42```)

C’est léger, efficace, et cohérent avec l’esprit Linqlite.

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




Objectifs du SQL Tree :

> * Isolation : séparer la traduction LINQ de la génération de texte SQL.
> * Lisibilité : permettre de raisonner facilement sur la requête.
> * Extensibilité : ajouter de nouveaux patterns sans tout casser.

## Générateur SQL et exécution
Une fois le SQL Tree construit, Linqlite le confie à un générateur SQL spécialisé pour SQLite.

### Générateur SQL
Responsabilités :

1. Traduire le SQL Tree en texte SQL déterministe :

```sql
SELECT Id, Name, DateTaken
FROM Photo
WHERE DateTaken >= @p0
ORDER BY DateTaken DESC
```

2. Gérer les paramètres :  
Générer des paramètres nommés (```@v0```, ```@v1```, …) et leur associer les valeurs.

3. Respecter SQLite :  
Types, syntaxe, fonctions, limitations spécifiques.

## Exécution & hydratation
Une fois le SQL et les paramètres générés :

> * Ouverture de la connexion SQLite.
> * Création d’une commande ADO.NET.
> * Exécution (```ExecuteReader```, ```ExecuteScalar```, etc.).

## Hydratation des objets :

> * mapping des colonnes vers les propriétés du type T
> * gestion des conversions (```→ ```, ```→ ```, etc.)
> * gestion des ```/ valeurs par défaut

Exemple côté utilisateur :

```csharp
var adults = photos
    .Where(p => p.Age >= 18)
    .Select(p => new { p.Name, p.Age })
    .ToList();
```
Linqlite s’occupe du reste : LINQ → SQL → SQLite → objets.

## Gestion du schéma : ```EnsureTablesCreated```
Pour coller à l’esprit “Lite” et éviter les scripts de migration SQL, Linqlite propose un mécanisme simple :

Le schéma est dérivé du modèle C#, et évolue automatiquement.

### Enregistrement des entités
À chaque appel à ```Table<T>()```, le provider enregistre le type ```T``` :

```csharp
var photos = provider.Table<Photo>(); // enregistre Photo
var tags   = provider.Table<Tag>();   // enregistre Tag
Ces types alimentent la gestion du schéma.
```
### ```EnsureTablesCreated```
La méthode ```EnsureTablesCreated()``` :

Parcourt tous les types enregistrés.

Pour chaque type :

> * crée la table si elle n’existe pas (```CREATE TABLE IF NOT EXISTS```)
> * ajoute les colonnes manquantes (```ALTER TABLE ADD COLUMN```) avec ```NOT NULL DEFAULT``` si le type de la propriété n'est pas nullable

### Création de table
À partir du type C#, Linqlite :

> * détermine le nom de la table (par défaut : nom du type)
> * inspecte les propriétés publiques mappées
> * mappe types C# → types SQLite (```INTEGER```, ```TEXT```, ```REAL```, etc.)
> * génère un ```CREATE TABLE IF NOT EXISTS```...

### Évolution de table (```ALTER TABLE```)
Pour gérer les évolutions :

> * lit la structure existante via PRAGMA table_info(TableName)
> * compare les colonnes existantes avec les propriétés du modèle C#
> * pour chaque propriété manquante, génère un ALTER TABLE ADD COLUMN

Gestion des ```NOT NULL``` / ```DEFAULT``` :

Propriété non nullable en C#  
→ colonne ```NOT NULL``` avec ```DEFAULT``` adapté (```0```, ```''```, etc.)

Propriété nullable en C#  
→ colonne nullable, sans DEFAULT

L’application reste responsable d’une éventuelle reprise métier si nécessaire, mais la structure de base est gérée automatiquement.

# Extensibilité et principes d’architecture
Linqlite est conçu pour rester simple, mais extensible.

Principes directeurs :

> * Séparation des responsabilités : Provider, SQL Tree, visitors, génération SQL, schéma : chacun son rôle.
> * Pas de magie cachée : Le comportement doit être prévisible et lisible.
> * Ciblage SQLite assumé : Pas de couche d’abstraction multi‑SGBD. Tout est optimisé pour SQLite.

Points d’extension possibles :

> * ajout de nouveaux opérateurs LINQ supportés
> * personnalisation des conventions de nommage (nom de table, nom de colonne, etc.)
> * autres...