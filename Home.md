Welcome to the NPoco.Migrations wiki!

# Getting started (Migrator)

The Migrator-class is pretty simple to initialize. Just call one of its constructors. e.g.:

```csharp
using (var database = new NPoco.Database("connectionStringName"))
{
    var migrator = new NPoco.Migrations.Migrator(database);
    //Your migration code
}
```

# Creating a table

Any IQueryProvider-returned by the migrator needs to be executed by calling the Execute-method. CreateTable is one of these IQueryProviders.

```csharp
migrator.CreateTable("Model")
    .AddColumn("Id", typeof(int)).SetPrimaryKey(true)
    .AddColumn("Name", typeof(string))
    .Execute();
```

# Altering a table

Altering a table is as simple as creating one.

```csharp
migrator.AlterTable("Model")
    .AddColumn("Age", typeof(int))
    .Execute();
```


# MigrationBuilder

Now when to run your migration builds? Well... The MigrationBuilder handles this for you.

[View the documentation on the MigrationBuilder for more info](https://github.com/Flaeng/NPoco.Migrations/wiki/MigrationBuilder) :)

