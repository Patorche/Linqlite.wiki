# 🧩 Linqlite — Un provider Linq minimaliste simple et efficace… pour Sqlite

Bienvenue dans Linqlite, un provider LINQ conçu pour ceux qui ont envie de comprendre ce qui se passe sous le capot — et qui souhaitent utiliser un moteur simple, plutôt qu'un énrome framework pour des besoins modestes

Linqlite, c’est un peu comme un bon espresso :
petit, intense, efficace, et sans mousse inutile.

## 🎯 Objectif du projet
Linqlite a été créé avec une idée simple :

Offrir un provider LINQ léger, lisible, extensible et maintenable.

Pas de magie noire, pas de génération de code obscure, pas de pipeline ésotérique.
Juste du C#, des expression trees, un SQL builder propre, et une architecture qui respire.

Le projet est né de l'envie de profiter de la puissance de Linq dans des applications qui utilisent des petites bases de données.
Plus besoin d'écrire ses requêtes SQL dans tous les sens et pour chaque besoin. 

## 🗄️ Aujourd’hui : un provider 100 % SQLite

Linqlite est actuellement orienté exclusivement vers SQLite.

Il ne cherche pas à être universel, mais à être bon dans ce qu’il fait.

Son utilisation se résume à trois étapes :

> * Instancier un provider avec un simple nom de fichier SQLite
> * Générer la base si elle n’existe pas encore
> * Instancier des tables LINQ (oui, on va reparler du nom…)

S’amuser avec LINQ comme si de rien n’était

Pas de configuration XML, pas de migrations ésotériques, pas de magie.
Juste du code clair.

## 🚀 Ce que Linqlite sait faire
> * Analyser des requêtes LINQ via un visitor clair et modulaire
> * Construire un arbre SQL cohérent et typé
> * Générer du SQL propre, lisible et déterministe
> * Exécuter la requête et hydrater les objets
> * Gérer les projections, les sélections, les filtres, les agrégations…

Linqlite ne cherche pas à remplacer EF Core ou Dapper.

Il cherche à être facile à mettre en place, compréhensible, maîtrisable, plaisant à utiliser et léger.

Conçu pour Sqlite, son utilisation est simple.

