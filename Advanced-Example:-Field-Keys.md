
## !!! This section needs an update for **SmartConfig v2** !!!


# How to use custom field keys?

Here we'll go one step further and see how to use custom field keys so that we can add different settings for all kinds of environments or versions.

Custom field keys or just field keys allow you to specify additional criteria for selecting settings. If you for example want to run the same application in two different environments and want to use for each of them different settings you need to specify an aditional key so that **SmartConfig** knows which one it should load.

## Review

Before we start extending our configuration let's see what we already have.

In the `app.config` file we defined the connection string and the database config table name:

## app.config
```xml
<connectionStrings>
    <add name="ExampleDb" connectionString="..." />
</connectionStrings>
<appSettings>
    <add key="DbConfigTableName" value="ExampleConfigTable" />
</appSettings>
```

We specified the configuration:

### ExampleAppConfig.cs
```cs
[SmartConfig]
static class ExampleAppConfig
{
    public static class ConnectionStrings
    {
        public static string ExampleDb;
    } 
    public static class AppSettings
    {   
        public static string DbConfigTableName;
    }
}
```

And loaded it with:

### Program.cs
```cs
SmartConfigManager.Load(typeof(ExampleAppConfig), new AppConfig());
```

Then we used these settings to load the actual _big_ configuration from the database that has the schema:

```sql
CREATE TABLE [dbo].[ExampleConfigTable]
(
   [Name] NVARCHAR(255) NOT NULL, 
   [Value] NVARCHAR(MAX) NULL, 
   PRIMARY KEY ([Name])
)
```

And we created another static class for it:

```cs
[SmartConfig]
static class ExampleDbConfig
{
    public static string Welcome;
}
```

Then we loaded the configuration:

```cs
SmartConfigManager.Load(typeof(ExampleDbConfig), new SqlClient<BasicConfigElement>()
{
    ConnectionString = ExampleAppConfig.ConnectionStrings.ExampleDb,
    TableName = ExampleAppConfig.AppSettings.DbConfigTableName"
});

And used it:

```cs
Console.WriteLine(ExampleDbConfig.Welcome);
```

## Extending SmartConfig

We take what we already have and extend it a bit. First we will add two new columns to the database: `Environment` and `Version`:

```sql
CREATE TABLE [dbo].[ExampleConfigTable]
(
   [Environment] NVARCHAR(50) NOT NULL , 
   [Version] NVARCHAR(50) NOT NULL, 
   [Name] NVARCHAR(255) NOT NULL, 
   [Value] NVARCHAR(MAX) NULL, 
   PRIMARY KEY ([Environment], [Version], [Name])
)
```

Now to be able to read it we need to extend the Entity-Model for this table:

```cs
public partial class CustomConfigElement : BasicConfigElement, IEnvironment, IVersion
{
    [Key]
    [StringLength(50)]
    [Column(Order = 2)]
    public string Environment { get; set; }

    [Key]
    [StringLength(50)]
    [Column(Order = 3)]
    public string Version { get; set; }
}
```

We created the `CustomCofnigElement` class by deriving it from the `BasicConfigElement` and added two new properties for our new keys. It also implements two interfaces that we will use for filtering.

Our config class also needs an adjustment. We add a field key to it and specify the version we want to use:

```cs
[SmartConfig]
[FieldKey("Version=1.1.0")]
static class ExampleDbConfig
{
    public static string Welcome;
}
```

We also need a filtering for the new criteria so we create a new method that will chose a filter requested by **SmartConfig** where the first argument are the config elements to be filtered and the second one is the field key and its value:

### Program.cs
```cs
private static IEnumerable<CustomConfigElement> FilterBy(IEnumerable<CustomConfigElement> elements, KeyValuePair<string, string> keyValue)
{
    switch (keyValue.Key)
    {
    case CommonKeys.Environment: return CommonFilters.FilterByEnvironment(elements, keyValue.Value).Cast<CustomConfigElement>();
    case CommonKeys.Version: return CommonFilters.FilterBySemanticVersion(elements, keyValue.Value).Cast<CustomConfigElement>();
    default: throw new IndexOutOfRangeException("Filter function not found.");
    }
}
```

Now we are ready to load it but we also need to specify another field key and of course the filters:

```cs
SmartConfigManager.Load(typeof(ExampleDbConfig), new SqlClient<BasicConfigElement>()
{
    ConnectionString = ExampleAppConfig.ConnectionStrings.ExampleDb,
    TableName = "ExampleConfigTable",
    Keys = new Dictionary<string, string>() 
    {
        { CommonKeys.Environment, ExampleAppConfig.AppSettings.Environment } 
    },
    FilterBy = FilterBy
});
```

And we're done!

```cs
Console.WriteLine(ExampleDbConfig.Welcome);
```

Good coding!