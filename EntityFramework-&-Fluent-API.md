## EntityFramework
An Object-Relational Mapping (ORM) framework which lets you work with your database using an object-oriented approach. In a nutshell, it is used to map objects in your program with data in your database, replacing the manual writing of SQL scripts in your code, thus producing more clean and organized code.

For more info:

https://learn.microsoft.com/en-us/ef/ef6/

https://www.entityframeworktutorial.net/code-first/what-is-code-first.aspx

## Fluent API
Used for code-first mapping and configuration of entities' properties in your program.

For more info:

https://learn.microsoft.com/en-us/ef/ef6/modeling/code-first/fluent/relationships

https://www.entityframeworktutorial.net/code-first/fluent-api-in-code-first.aspx

## EntityFramework Basic CRUD
This guide will focus on basic CRUD (Create, Read, Update, Delete) operations using EntityFramework. For more info on EntityFramework or Fluent API, visit the links or watch tutorial videos.

### Entity class definition
Let's use the Language entity as an example. This is the entity's class definition, Id refers to "language_id" and Name refers to "name" in its database table.
```
    public class Language
    {
        public int Id { get; set; }
        public String Name { get; set; }
    }
```

### Entity configuration
We can use Fluent API to configure/map the properties of the entity.
```
    public class LanguageConfiguration : EntityTypeConfiguration<Language>
    {
        public LanguageConfiguration() : base()
        {
            // Table name
            ToTable("languages");

            // Primary Key
            HasKey<int>(x => x.Id);

            // Column mappings
            Property(x => x.Id)
                .HasColumnName("language_id")
                .HasDatabaseGeneratedOption(DatabaseGeneratedOption.Identity)
                .IsRequired();

            Property(x => x.Name)
                .HasColumnName("name")
                .HasMaxLength(50)
                .IsRequired();

            // Indexes
            HasIndex(x => x.Name)
                .IsUnique();
        }
    }
```

### Create
Create a new entity object and insert it into the DB using the .Add() method.

Instead of:
```
    string connStr = "server=localhost;user=root;database=x;port=3306;password=******";
    MySqlConnection conn = new MySqlConnection(connStr);

    conn.Open();

    string query = "INSERT INTO languages (name) VALUES ('Japanese');";
    MySqlCommand cmd = new MySqlCommand(query, connection);
    MySqlDataReader reader = cmd.ExecuteReader();

    conn.Close();
```
You can do this:
```
    DataContext dataContext = new DataContext("server=localhost;user=root;database=x;port=3306;password=******");

    var newLanguage = new Language()
    {
        Name = "Japanese"
    };

    dataContext.Languages.Add(newLanguage);

    dataContext.SaveChanges();
```

### Read
Directly access the Languages objects via the context object.

Instead of:
```
    string connStr = "server=localhost;user=root;database=x;port=3306;password=******";
    MySqlConnection conn = new MySqlConnection(connStr);

    conn.Open();

    string query = "SELECT * FROM languages;";
    MySqlCommand cmd = new MySqlCommand(query, connection);
    MySqlDataAdapter adt = new MySqlDataAdapter(query, connection);
    DataTable dt = new DataTable("Languages");
    adt.Fill(dt);

    conn.Close();
```
You can do this:
```
    DataContext dataContext = new DataContext("server=localhost;port=3306;database=database;uid=root;password=******");

    var languageList = dataContext.Languages.ToList();
```
You get the point right?

### Update
Query the entity you want to update, and modify its properties' values.
```
    var japaneseLanguage = dataContext.Languages.SingleOrDefault(x => x.Name == "Japanee");

    japaneseLanguage.Name = "Japanese";
            
    dataContext.SaveChanges();
```

### Delete
Query the entity you want to delete, and use the .Remove() method.
```
    dataContext.Languages.Remove(dataContext.Languages.SingleOrDefault(x => x.Name == "Japanese"));

    dataContext.SaveChanges();
```