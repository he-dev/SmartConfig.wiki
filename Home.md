Welcome to the SmartConfig!

## TL;DR
**SmartConfig** is a simple to use configuration framework.

## Why another one?
Because I did't find anything simplier and more powerful! **SmartConfig**'s main goal is simplicity. A configuration should be set up in few minutes but most of the time we spend hours writing them over and over again. It's over.

## How does it work?
**SmartConfig** is just a static class with a bunch of static fields that are filled with values from the source you specify. Currently it can read the two most popular ones: the _App.config_ file and a _SQL Server_ database. It is however very easy to add your own source.

## Where can I get it?
You can install the current pre-release version via the NuGet package manager: _Install-Package SmartConfig -Pre_
https://www.nuget.org/packages/SmartConfig/

## Features
- Strongly typed values.
- Supports the most common types: value types, JSON, XML, colors, enums, DateTime, string.
- Value validation (on load and on update).
- Optional & default settings.
- Extendable filters. The most simple setting contains only a name and a value. If you need additional criteria for finding them you can add more columns like Environment or Version.
- Multiple configurations in a single storage.
- Multiple data sources: app.config (read-only) (connectionsStrings & appSettings), SQL database (read-write)
- Extendibility. You can write your own data source and value converters.

### Example

Let's assume we'd like to use a database for our configuration and we want to use different settings for each  environments and version.

The first thing to do is to define a connection string in the app.config file:

## app.config
```xml
<connectionStrings>
    <add name="ExampleDb" connectionString="..." />
</connectionStrings>
<appSettings>
    <add key="Environment" value="Example" />
</appSettings>
```

To read this connection string we'll create the first SmartConfig by defining a static class with the SmartConfigAttribute. We define one nested class that will represent the _connectionStrings_ section in the app.config. The ExampleDb field is the name of the connection string.

## ExampleAppConfig.cs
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
        public static string Environment;
    }
}
```

It is important vor validation that we use the right data types for the fields. SmartConfig is able to parse a lot of various data types. If you don't find what you need you can write your own converter and let SmartConfig use it.

Next we need to load it:

## Program.cs
```cs
SmartConfigManager.Load(typeof(ExampleAppConfig), new AppConfig());
```
In the first parameter we specify which configuration we want to load and in the second parameter its data source which is in this case the app.config file. That's all. We can now use it.

Now we create our database configuration.

To read a welcome message we create a configuration like this one:

```cs
[SmartConfig(Name = "ExampleApp")
[CustomKey("Version=1.0.0")]
static class ExampleDbConfig
{
    [Optional]
    public static string Welcome = "Hallo World!";
}
```

Here we specify that the configuration's name is "ExampleApp" (in case we had others) and its version is the "1.0.0". 

We also set a default value here in case there is value in the source. It is possible because we marked this field as optional. Without this attribute SmartConfig would throw an exeption if we didn't provide a value.

Finaly we load it:

```cs
SmartConfigManager.Load(typeof(ExampleDbConfig), new SqlClient<BasicConfigElement>()
{
    ConnectionString = ExampleAppConfig.ConnectionStrings.ExampleDb,
    TableName = "ExampleConfigTable"
});
```

We use the SqlClient as a data source. We use the connection string from the previous configuration and we need to specify the table name of our configuration. The table looks like this:

```sql
CREATE TABLE [dbo].[ExampleConfigTable]
(
   [Environment] NVARCHAR(50) NOT NULL , 
   [Version] NVARCHAR(50) NOT NULL, 
   [Name] NVARCHAR(255) NOT NULL, 
   [Value] NVARCHAR(MAX) NULL, 
   PRIMARY KEY ([Environment], [Name], [Version])
)
```

There is however one catch in this load procedure. The environment is missing. Let's extend it because the BasingConfigElement provides only a Name and a Value.

As we work with the Entity Framework we create a new Entity so that SmartConfig can load the additional criteria:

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

We also need to extend the loading part:

```cs
SmartConfigManager.Load(typeof(ExampleDbConfig2), new SqlClient<CustomConfigElement>()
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

The environment is added as a part of a complex key.

The last step is to add filters for the two additional criteria. For this we create a static method and assign it to the FilterBy property of the SqlClient.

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

And we're done!

```cs
Console.WriteLine(ExampleDbConfig.GoodBye);
```

Good coding!