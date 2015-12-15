This section explains how to use **`SmartConfig`**.

---

With **`SmartConfig`** you can use several data sources for your settings. It currently supports:

- [`app.config`](#app-config)
- [`XML`](#xml)
- [`Database`](#database)
- [`Registry`](#registry)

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

## Registry

With v4.1 you can use a new data source which is the `RegistrySource`. It allow you to read from/write to windows registry.

This source requires as the first parameter the hive-key and as the second one your settings base path. Because the registry types can be directly mapped to `.NET` you can use `int`, `string` and `byte[]` for the setting types.

Should a key or value name have a non c# identifier name you can now add the `SettingNameAttribute` to use a different name.

```cs
[SmartConfig]
static class ExampleRegistryConfig
{
    public static class Properties
    {
        public static IDataSource DataSource { get; } = new RegistrySource<Setting>(Registry.CurrentUser, @"Software\SmartConfig");
    }

    public static byte[] REG_BINARY_TEST { get; set; }

    public static int REG_DWORD_TEST { get; set; }

    public static string REG_SZ_TEST { get; set; }

    [Optional]
    public static string REG_SZ_TEST2 { get; set; }

    [SettingName("New Key #1")]
    public static class NewKey1
    {
        [SettingName("New Value #1")]
        public static string NewValue1 { get; set; }
    }
}
```