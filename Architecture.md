# Vue d’ensemble

Linqlite est composé de quelques blocs bien séparés, chacun avec une responsabilité claire :

> * Provider SQLite
> * Sources LINQ (```TableLite<T>```)
> * Analyse des expressions (visitors LINQ)
> * Arbre SQL (SQL Tree)
> * Générateur SQL
> * Exécution & hydratation
> * Gestion du schéma (création/évolution des tables)

L’objectif est simple :
prendre une requête LINQ, la transformer en SQL SQLite propre, l’exécuter, et retourner les résultats… sans magie ni surprise.

## Composant central : le provider SQLite
Le point d’entrée de Linqlite est le provider : ```LinqSqliteProvider```.

Responsabilités principales :

Connexion : Gérer la chaîne de connexion SQLite à partir d’un nom de fichier.
Tables enregistrées : Maintenir la liste des types d’entités déclarés via Table<T>().
Exposition des tables : Fournir Table<T>(), qui retourne une instance de TableLite<T>.
Gestion du schéma : Déléguer à un composant dédié la création / mise à jour des tables (EnsureTablesCreated).

Exemple d’utilisation :

```csharp
var provider = new LinqLiteProvider("photolab.db");

var photos = provider.Table<Photo>();
var tags   = provider.Table<Tag>();

provider.EnsureTablesCreated();
```
Le provider reste volontairement mince : il orchestre, il ne fait pas tout lui-même.

## Sources Linq : ```TableLite<T>```
Les tables sont exposées via ```TableLite<T>```, une implémentation légère de IQueryable<T>.

Rôle de ```TableLite<T>``` :

Point d’entrée LINQ :  
Permet d’écrire des requêtes du type :

```csharp
var recentPhotos = photos
    .Where(p => p.DateTaken >= someDate)
    .OrderByDescending(p => p.DateTaken);
```
Stockage du contexte :  
Conserve une référence au provider et à l’expression LINQ courante.

Déclenchement de l’exécution :  
Lorsque la requête est matérialisée (```ToList()```, ```FirstOrDefault()```, etc.), ```TableLite<T>``` délègue au provider / exécuteur la conversion en SQL + exécution.

Côté API, le code utilisateur ne voit que :

```csharp
var photos = provider.Table<Photo>();
```
… mais en coulisses, c’est bien une TableLite<Photo> qui porte l’arbre d’expressions.

## Analyse LINQ et arbre SQL
Lorsqu’une requête LINQ est exécutée, Linqlite :

Récupère l’expression LINQ associée à la source (Expression de IQueryable).

Traverse cette expression avec un visitor dédié.

Construit un arbre SQL (SQL Tree) indépendant des détails de LINQ.

## Visitor LINQ
Un visitor parcourt l’arbre d’expressions et traduit :

> * Filtres (```Where```)
> * Projections (```Select```)
> * Tri (```OrderBy```, ```ThenBy```)
> * Pagination (```Skip```, ```Take```)
> * Agrégations simples (```Count```, ```Any```, ```First```, etc.)
Chaque nœud LINQ est mappé à un élément de l’arbre SQL

## SQL Tree
L’arbre SQL est une représentation intermédiaire, typée et lisible, par exemple :

```SqlSelect```
```SqlFrom```
```SqlWhere```
```SqlOrderBy```
```SqlColumn```
```SqlParameter```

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