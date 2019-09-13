Welcome to the NPoco.Migrations wiki!

# Getting started (Migrator)

The Migrator-class is pretty simple to initialize. Just call one of its constructors. e.g.:

```csharp
using (var database = new NPoco.Database("connectionStringName"))
{
    using (var migrator = new NPoco.Migrations.Migrator(database))
    {
        //Your migration code
    }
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

# Supported databasetypes

Please be aware that not all databasetypes that are supported by NPoco is supported by NPoco.Migrations.

Current support:

![SqlServer2012 Supported](https://img.shields.io/badge/SqlServer2012-Supported-green)

![SqlServer2008 Supported](https://img.shields.io/badge/SqlServer2008-Supported-green)

![SqlServer2005 Supported](https://img.shields.io/badge/SqlServer2005-Supported-green)

![PostgreSQL Not tested/supported](https://img.shields.io/badge/PostgreSQL-Not%20tested%2Fsupported-red)

![Oracle Not tested/supported](https://img.shields.io/badge/Oracle-Not%20tested%2Fsupported-red)

![OracleManaged Not tested/supported](https://img.shields.io/badge/OracleManaged-Not%20tested%2Fsupported-red)

![MySQL Not tested/supported](https://img.shields.io/badge/MySQL-Not%20tested%2Fsupported-red)

![SQLite Supported](https://img.shields.io/badge/SQLite-Supported-green)

![SQLCe Supported](https://img.shields.io/badge/SQLCe-Supported-green)

![Firebird Semi supported](https://img.shields.io/badge/Firebird-Semi%20supported-yellowgreen)

_Firebird cannot handle DateTimeOffset, Guid, Byte[], Char[] and object-column types or autoincremented primary keys yet_

# Current priorities

These are just my priorities - Fell free to submit a pull request that creates support for any of the databasetypes not yet supported. 

1) Firebird support
2) MySql support
3) PostgreSQL support
4) (everything else)
