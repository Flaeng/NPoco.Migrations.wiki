```csharp
//The Day1 class contains the code we created on day 1
class Day1
{
    //First we create our model that we want to hold the data
    //For now our requirements are just a table of names with an auto incremented id
    [TableName("TestModel")]
    public class TestModel
    {
        public int Id { get; set; }
        public string Name { get; set; }
    }

    //So now we create our migration-step that creates our tabel, so that when we deploy our code and run it in the production enviroment it will create the table itself
    public class Migrationv1_0 : IMigration
    {
        public void Execute(Migrator Migrator, Database Database)
        {
            //Create the table with the two columns representing our models properties
            Migrator.CreateTable("TestModel")
                .AddColumn("Id", typeof(int)).SetPrimaryKey(true)
                .AddColumn("Name", typeof(string))
                .Execute();

            //We insert two models so that there are some data in our database. You dont have to do this - you can imagine two users being created through the day
            Database.Insert(new Day1.TestModel { Name = "John Doe" });
            Database.Insert(new Day1.TestModel { Name = "Jane Doe" });
        }
    }

    //Now we have to create our migration. This code should be runned every time your application launches
    //For now we only have one migration-step, so we create a new MigrationBuilder with our migration-step and execute it
    //The MigrationBuilder will log the migration-name and version when a migration is completed (in a database it creates itself called "_migrations") 
    public static void Run(DbConnection connection)
    {
        using (var database = new Database(connection))
        {
            new MigrationBuilder("MyMigrations", database)
                .Append<Migrationv1_0>(new Version(1, 0))
                .Execute();
        }
    }
}

//Day 2 - You're well rested and back to work
//And the customer has sent you an email that they want to log users names as firstname and surname
//"No problem" you say - and here's how you do it
class Day2
{
    //First you need to add the two new properties to the model (Firstname and Surname)
    [TableName("TestModel")]
    public class TestModel
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public string Firstname { get; set; }
        public string Surname { get; set; }
    }

    //Then create a new migration-step that fits the new requirement
    class Migrationv1_1 : IMigration
    {
        public void Execute(Migrator Migrator, Database Database)
        {
            //Add the columns to the table
            Migrator.AlterTable("TestModel")
                .AddColumn("Firstname", typeof(string), allowNull: true)
                .AddColumn("Surname", typeof(string), allowNull: true)
                .Execute();

            //Loop through our existing models and split the name into firstname and surname
            foreach (Day2.TestModel model in Database.Fetch<Day2.TestModel>())
            {
                var split = model.Name.Split(' ');
                model.Firstname = split[0];
                model.Surname = String.Join(" ", split.Skip(1));
                Database.Update(model);
            }
        }
    }

    //You then append the new migration to your builder and deploy
    public static void Run(DbConnection connection)
    {
        using (var database = new Database(connection))
        {
            new MigrationBuilder("MyMigrations", database)
                .Append<Day1.Migrationv1_0>(new Version(1, 0))
                .Append<Day2.Migrationv1_1>(new Version(1, 1))
                .Execute();
        }
    }
}
```