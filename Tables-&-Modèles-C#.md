Linqlite utilise un système d’attributs explicites pour mapper vos classes C# vers des tables SQLite.
Chaque propriété persistée doit être décorée avec un attribut Column, et des attributs optionnels permettent de définir les contraintes SQL, les clés, les index, les relations et les règles d’unicité.

Cette page décrit en détail :
* les attributs disponibles
* leur impact sur le schéma SQLite
* les conventions de mapping
* la création et l’évolution automatique des tables

# Attribut Table (Obligatoire)

```csharp
[Table("photos")]
public class Photo : SqliteEntity { }
```

# Attribut Column (obligatoire)
Chaque propriété persistée doit être décorée avec :

```csharp
[Column("column_name")]
public string? Name { get; set; }
```

Note : une propriété peut être un objet qui mappe des colonnes.

Exemple : 
```csharp
public class Photo : SqliteEntity
{
    [Column()]
    public Localisation Localisation { get; set; }
}

public class Localisation : SqliteEntity 
{
    [Column("latitude")]
    public double Latitude { get; set;}
    [Column("longitude")]
    public double Longitude { get; set;}
}

```

# Attribut PrimaryKey
Déclare une clé primaire.

```csharp
[Column("id")]
[PrimaryKey(AutoIncrement = true)]
public long? Id { get; set; }
```
Génère :

```sql
id INTEGER PRIMARY KEY AUTOINCREMENT
```
Notes :

SQLite n’autorise l’auto‑incrément que sur un ```INTEGER PRIMARY KEY```
la propriété peut être nullable (```long?```)
Linqlite gère automatiquement la récupération de la clé après insertion


# Attribut NotNull
Force la colonne à être NOT NULL, même si la propriété est nullable en C#.

```csharp
[NotNull]
public DateTime? TakenDate { get; set; }
```
Génère :

```sql
takendate TEXT NOT NULL DEFAULT ''
```
Pourquoi un ```DEFAULT ```?

SQLite refuse ```ALTER TABLE ADD COLUMN ... NOT NULL``` sans valeur par défaut

Linqlite génère un ```DEFAULT ```cohérent avec le type

# Attribut Unique
Déclare une contrainte UNIQUE sur une seule colonne.

```csharp
[Column("filename")]
[Unique(OnConflict = ConflictAction.Ignore)]
public string? Filename { get; set; }
```
Génère :

```sql
UNIQUE(filename) ON CONFLICT IGNORE
```
# Attribut UniqueGroup (unicité multi‑colonnes)
Permet de définir une contrainte UNIQUE sur plusieurs colonnes.

```csharp
[Column("filename")]
[UniqueGroup("fullpath", OnConflict = ConflictAction.Ignore)]
public string? Filename { get; set; }

[Column("folder")]
[UniqueGroup("fullpath", OnConflict = ConflictAction.Ignore, IsUpsertKey = true)]
public string? Folder { get; set; }
```

Génère :

```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_photo_fullpath
ON Photo(filename, folder)
ON CONFLICT IGNORE;
```
Fonctionnalités :
* plusieurs propriétés peuvent appartenir au même groupe
* OnConflict définit la stratégie SQLite (```IGNORE```, ```REPLACE```, etc.)
* ```IsUpsertKey = true``` indique que cette colonne participe à l’```UPSERT```

# Attribut ForeignKey
Déclare une clé étrangère vers une autre table.

```csharp
[Column("album_id")]
[ForeignKey(typeof(Album), "id", true)] // Delete cascade
public long? AlbumId { get; set; }
```
Génère :

```sql
FOREIGN KEY(album_id) REFERENCES Album(id) ON DELETE CASCADE
```

# Nullabilité & valeurs par défaut
Linqlite combine :

la nullabilité C# (```string?``` vs ```string```)
les attributs (```NotNull```)
les valeurs par défaut C# (```= ""```, ```= 0```, etc.)

Règles :
| Cas                   | Colonne SQL           |
|-----------------------|-----------------------|
| Propriété non nullable| ```NOT NULL DEFAULT```|
| Propriété nullable    | Colonne nullable      |
| ```[NotNull]```       | ```NOT NULL DEFAULT```|

### Mapping des types C# → SQLite

|Type C#                   | Type Sqlite       |
|--------------------------|-------------------|
|Type C#	           |Type SQLite        |
|```int```, long           |```INTEGER```      |
|```bool```                |```INTEGER (0/1)```|
|```float```, ```double	```|```REAL```         |
|```decimal```             |```REAL```         |
|```string```              |```TEXT```         |
|```DateTime```            |```EXT ```         |
|```Guid```                |```TEXT```         |
|```enum```                |```INTEGER```      |
|```T?``` (nullable)	   |même type, nullable|

### Création & évolution du schéma
Lors de :

```csharp
provider.EnsureTablesCreated();
```
Linqlite :

1. lit les attributs du modèle
2. génère un CREATE TABLE IF NOT EXISTS
3. compare les colonnes existantes via PRAGMA table_info
4. ajoute les colonnes manquantes via ALTER TABLE ADD COLUMN
5. crée les index uniques (Unique, UniqueGroup)
6. ajoute les clés étrangères (FOREIGN KEY)

Linqlite ne **supprime jamais** de colonne.

### Exemple complet
```csharp
public class Photo
{
    [Column("id")]
    [PrimaryKey(AutoIncrement = true)]
    public long? Id { get; set; } = -1;

    [Column("filename")]
    [Unique(OnConflict = ConflictAction.Ignore)]
    public string? Filename { get; set; } = string.Empty;

    [Column("takendate")]
    [NotNull]
    public DateTime? TakenDate { get; set; } = DateTime.Now;

    [Column("folder")]
    [UniqueGroup("fullpath", OnConflict = ConflictAction.Ignore, IsUpsertKey = true)]
    public string? Folder { get; set; } = string.Empty;

    [Column("width")]
    public int? Width { get; set; } = 0;
}
```
SQL généré :

```sql
CREATE TABLE IF NOT EXISTS Photo (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    filename TEXT DEFAULT '',
    takendate TEXT NOT NULL DEFAULT '',
    folder TEXT DEFAULT '',
    width INTEGER DEFAULT 0,
    UNIQUE("filename","folder") ON CONFLICT IGNORE,
    PRIMARY KEY("id" AUTOINCREMENT)
);

```
