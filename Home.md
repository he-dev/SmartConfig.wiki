Welcome to the SmartConfig!

**SmartConfig** is a simple to use configuration utility that can save you hours developing configurations over and over again. It is easily set-up and ready to use. Currently it can read two most popular sources which are the app.config file and a SQL Server database. SmartConfig has two dependencies: Newtonsoft.JSON and Entity Framework.

It is available as a NuGet package.

## Features
- Strongly typed values.
- Supports the most common types: value types, JSON, XML, colors, enums, DateTime, string.
- Value validation (on load and on update).
- Optional and nullable values.
- Multiple environments when using a database. Yan specify different values for different environments.
- Versioning when using a database. You can specify different version for each value so that you can still run an older version of you application.
- Multiple configurations when using a database.
- Multiple data sources: app.config (read-only) (connectionsStrings & appSettings), SQL database (read-write)
- Extendibility. You can write your own data source and value converters.

## Example

Let's assume we'd like to use a database for the configuration. 

The first thing to do is to define a connection string in the app.config file as usual:

### app.config
```xml
<connectionStrings>
    <add name="ExampleDb" connectionString="..." />
</connectionStrings>
```

To be able to use it we'll create the first SmartConfig:

### ExampleAppConfig.cs
```cs
[SmartConfig]
static class ExampleAppConfig
{
    public static class ConnectionStrings
    {
        public static string ExampleDb;
    }    
}
```

A configuration is simple static class with static fields and/or nested classes inside. The names of the fields and nested classes are used to build keys. The types of the fields are used to validate the values. SmartConfig will read all the values from the specified data source and assign them to the provided fields.

Next we need to load it:

### Program.cs
```cs
SmartConfigManager.Load(typeof(ExampleAppConfig), new AppConfig());
```
In the first parameter we specify which configuration we want to load and in the second parameter its data source which is in this case the app.config file.

Now we can create our database configuration.

To read a welcome message we could create this configuration:

```cs
[SmartConfig(Name = "ExampleApp", Version = "1.0.0")]
static class ExampleDbConfig
{
    [Optional]
    public static string Welcome = "Hallo World!";
}
```

Here we specify that the configuration's name is "ExampleApp" (in case we had others) and its version is the "1.0.0". 

We also set a default value here in case there is no configuration. It is possible because we marked this field as optional. Without this attribute SmartConfig would throw an exeption if we didn't provide a value.

Finaly we load it:

```cs
SmartConfigManager.Load(typeof(ExampleDbConfig), new SqlServer()
{
    ConnectionString = ExampleAppConfig.ConnectionStrings.ExampleDb,
    TableName = "ExampleConfigTable"
});
```

In this case we use a SqlServer as a data source. We use the connection string from the previous configuration and we need to specify the table name of our configuration. It is created like this:

```sql
CREATE TABLE [dbo].[Table]
(
   [Environment] NVARCHAR(50) NOT NULL , 
   [Version] NVARCHAR(50) NOT NULL, 
   [Name] NVARCHAR(255) NOT NULL, 
   [Value] NVARCHAR(MAX) NULL, 
   PRIMARY KEY ([Environment], [Name], [Version])
)
```

And we're done!

```cs
Console.WriteLine(ExampleDbConfig.Welcome);
```

Good coding!
