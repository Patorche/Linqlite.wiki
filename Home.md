# 🏠 Linqlite — Home

Bienvenue dans le wiki de Linqlite, un provider LINQ minimaliste, élégant et entièrement dédié à SQLite.

Linqlite a un objectif simple :
> offrir une expérience LINQ fluide, prévisible et légère, sans ORM lourd, sans magie, et sans scripts de migration.

Ce wiki vous guide à travers l’architecture, les concepts clés et l’utilisation de Linqlite dans vos projets.

## Qu’est‑ce que Linqlite ?
Linqlite est un provider LINQ conçu pour :

* transformer vos requêtes LINQ en SQL SQLite propre et lisible
* exécuter ces requêtes via ADO.NET
* hydrater vos objets C#
* gérer automatiquement la création et l’évolution du schéma SQLite
* rester simple, léger et agréable à utiliser

Il ne cherche pas à remplacer un ORM complet.
Il vise la praticité, la transparence, et la maîtrise.

## Principes fondateurs
* Lite : pas de magie, pas de surcouche lourde
* Prévisible : LINQ → SQL → SQLite, sans surprise
* Auto‑évolutif : les tables s’adaptent à votre modèle C#
* Ciblé : optimisé exclusivement pour SQLite
* Lisible : SQL généré clair, déterministe, facile à déboguer
* Modulaire : architecture propre, composants séparés

### Fonctionnalités principales
Requêtes LINQ complètes
```Where```, ```Select```, ```OrderBy```, ```Skip```, ```Take```, ```Count```, etc.

### Génération SQL propre
```sql 
SELECT Id, Name, DateTaken 
FROM Photo 
WHERE DateTaken >= @p0 
ORDER BY DateTaken DESC
```
### Gestion automatique du schéma
* ```CREATE TABLE IF NOT EXISTS```
* ```ALTER TABLE ADD COLUMN``` pour les colonnes manquantes
* mapping C# → SQLite
* gestion des ```NOT NULL``` + ```DEFAULT ``` pour les types non nullables

### API simple et naturelle
```csharp
var provider = new LinqLiteProvider("photolab.db");

var photos = provider.Table<Photo>();
provider.EnsureTablesCreated();

var recent = photos
    .Where(p => p.DateTaken >= DateTime.Today.AddDays(-7))
    .ToList();
```

### Structure du wiki
**Architecture  **
Vue complète des composants internes : provider, SQL Tree, visitors, exécution, schéma.

(À venir) **Tables & Modèle C#**  
Comment Linqlite mappe vos classes vers SQLite.

(À venir) **Requêtes LINQ supportées**  
Liste des opérateurs pris en charge.

(À venir) **SQL généré**  
Exemples concrets de traduction LINQ → SQL.

(À venir) G**estion du schéma**  
Détails sur ```EnsureTablesCreated```, ```ALTER TABLE```, mapping des types, etc.

### Philosophie
* Linqlite n’est pas un ORM.
* Il ne gère pas :
* les relations complexes
* les migrations versionnées
* les proxys
* les conventions avancées

Et c’est volontaire.

Linqlite est un outil de travail, pas un framework tentaculaire.
Il vous laisse le contrôle, tout en vous simplifiant la vie.

### Commencer
1. Créez un provider SQLite
1. Déclarez vos tables via Table<T>()
1. Appelez EnsureTablesCreated()
1. Écrivez vos requêtes LINQ
1. Profitez

### Pourquoi Linqlite ?
* Parce que coder doit rester un plaisir.
* Parce que SQLite mérite un provider LINQ simple et propre.
* Parce que vous n’avez pas besoin d’un ORM de 20 Mo pour faire une requête SELECT.