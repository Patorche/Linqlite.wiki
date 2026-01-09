Linqlite utilise un système d’attributs explicites pour mapper vos classes C# vers des tables SQLite.
Chaque propriété persistée doit être décorée avec un attribut Column, et des attributs optionnels permettent de définir les contraintes SQL, les clés, les index, les relations et les règles d’unicité.

Cette page décrit en détail :
* les attributs disponibles
* leur impact sur le schéma SQLite
* les conventions de mapping
* la création et l’évolution automatique des tables

# Attribut Table (Obligatoire)
Si vous souhaitez définir explicitement le nom de la table :

```csharp
[Table("photos")]
public class Photo { }
```

# Attribut Column (obligatoire)
Chaque propriété persistée doit être décorée avec :

```csharp
[Column("column_name")]
public string? Name { get; set; }
Cet attribut définit :
```
le nom exact de la colonne SQLite
l’ordre de déclaration
la présence dans les ```ALTER TABLE```
Linqlite n’invente jamais de nom de colonne.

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
[ForeignKey(typeof(Album), "id", OnDelete = ForeignKeyAction.Cascade)]
public long? AlbumId { get; set; }
```
Génère :

```sql
FOREIGN KEY(album_id) REFERENCES Album(id) ON DELETE CASCADE
```
Notes :

Linqlite respecte les règles SQLite (clé étrangère activée via ```PRAGMA```)
les relations sont déclaratives mais non navigables (pas de lazy loading)

# Nullabilité & valeurs par défaut
Linqlite combine :

la nullabilité C# (```string?``` vs ```string```)
les attributs (```NotNull```)
les valeurs par défaut C# (```= ""```, ```= 0```, etc.)

Règles :
