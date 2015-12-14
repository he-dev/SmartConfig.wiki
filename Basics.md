This section explains how to use **`SmartConfig`**.

---

With **`SmartConfig`** you can use several data sources for your settings. It currently supports:

- [`app.config`](#app-config)
- [`XML`](#xml)
- [`Database`](#database)

## App.config

You've learned in the [[Introduction]] that you need to define static classes and properties that are used to create keys. The `AppConfigSource` however requires you define at least one of the two nested classes the specify which `app.config` section the settings apply to: `ConnectionStrings` and/or `AppSettings`.

```cs
[SmartConfig]
static class MusicPlayerConfig
{
    public static class ConnectionStrings
    {
        public static string MusicPlayerDb { get; set; }
    }

    public static class AppSettings
    {
        public static string Name { get; set; }
        public static decimal Position { get; set; }
    }
}
```

Loading setings is similar for all data sources. You only need to pay attention to the additional properties that the particul data source may require. The default data source is the `AppConfigSource` so don't have to specify anything else to use it.

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig));
```

## XML

To load configuration from a `XML` like this one:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<smartConfig>
  <setting name="MinimizeOnClose">true</setting>
  <setting name="LastSong.Name">Lorem ipsum</setting>
  <setting name="LastSong.Position">3.14</setting>
</smartConfig>
```

you need to specify a custom data source `XmlSource` that requires a `FileName` as a parameter:

```cs
[SmartConfig]
static class MusicPlayerConfig
{
    public static class Properties
    {
        public static IDataSource { get; } = new XmlSource("C:\Examples\MusicPlayerConfig.xml");
    }

    // ... settings
}
```

Then you can load it with this simple call:

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig));
```

## Database

In order to use a configuration stored in a database you need a table like this one:

Name|Value
----|-----
MinimizeOnClose|true
LastSong.Name|Lorem ipsum
LastSong.Position|3.14

With databases you use the `DbSource`. It requires a connection string and the name of the setting table:

```cs
[SmartConfig]
static class MusicPlayerConfig
{
    public static class Properties
    {
        public static IDataSource { get; } = new DbSource("name=MyConnectionString", "ExampleTable");
    }

    // ... settings
}
```

Then you can load it with this simple call:

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig));
```