This section explains how to use **`SmartConfig`**.

---

With **`SmartConfig`** you can use various data sources for your settings. 

It currently supports:

- [`app.config`](#app-config)
- [`XML`](#xml)
- [`Database`](#database)

## App.config

You've learned in the [[Introduction]] that you need to define static classes and fields that are used to create keys. This applies to all data sources with a small exception as far as the `app.config` is concered. Its structure requires to interpret the first nested class slightly differently. Here at the first level only two special names are allowed: `ConnectionStrings` and `AppSettings`:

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

Loading setings is similar for all data sources. You only need to pay attention to the additional properties that they required.

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new AppConfigSource());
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

...you need to use the the `XmlSource` that requires a `FileName`:

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new XmlSource()
{
    FileName = "MusicPlayerConfig.xml"
});
```

It can be either relative or absolute path.

## Database

In order to use a configuration stored in a database you need a table:

Name|Value
----|-----
MinimizeOnClose|true
LastSong.Name|Lorem ipsum
LastSong.Position|3.14

...and the right data source which is in this case the `Dbsource`. It requires a connection string _(you can take it from the `app.config` that you load like in the example above)_ and the table name:

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new DbSource()
{
    ConnectionString = "<omitted>",
    SettingsTableName = "MusicPlayerSetting"
});
```