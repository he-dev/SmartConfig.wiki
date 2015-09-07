This section explains how to use **`SmartConfig`**.

---

With **`SmartConfig`** you can use various data sources for your settings. 

It currently supports:

- `app.config`
- `XML`
- `Database`

### Load settings from app.config

When using the `AppConfigSource` you can read/write the `connectionStrings` and `appSettings` sections. A configuration for this data source requires at least one of the two special nested classes for each of the sections:

```cs
[SmartConfig]
static class MusicPlayerConfig
{
    public static class ConnectionStrings
    {
        public static string MusicPlayerDb;
    }

    public static class AppSettings
    {
        public static string Name;
        public static decimal Position;
    }
}
```

Loading setings is similar for all data sources. You only need to pay attention to the additional properties that they required:

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new AppConfigSource());
```

### Load settings from XML

```xml
<?xml version="1.0" encoding="utf-8" ?>
<smartConfig>
  <setting name="MinimizeOnClose">true</setting>
  <setting name="LastSong.Name">Lorem ipsum</setting>
  <setting name="LastSong.Position">3.14</setting>
</smartConfig>
```

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new XmlSource()
{
    FileName = "MusicPlayerConfig.xml"
});
```

### Load settings from Database

Name|Value
----|-----
MinimizeOnClose|true
LastSong.Name|Lorem ipsum
LastSong.Position|3.14

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new DbSource()
{
    ConnectionString = "[omitted]",
    SettingsTableName = "MusicPlayerSetting"
});
```