This section explains how **`SmartConfig`** works.

---

Settings are stored in tabular form with at least two columns: `Name` & `Value`. If you want to use additional criteria like `Environment` or `Version` see the [Advanced](Advanced) section.

Name|Value
----|-----
Setting1|Value1

Each setting is identified by a name (aka _Key_). Unlike other configuration systems **`SmartConfig`** doesn't use hardcoded strings. Instead, you create a `static class` with `static` fields that describe the configuration. The root class of the configuration requires however the `SmartConfigAttribute`. The structure of this class is then used to automatically generate names:

```cs
[SmartConfig]
static class MusicPlayerConfig
{
    public static bool MinimizeOnClose { get; set; }

    public static class LastSong
    {
        public static string Name { get; set; }
        public static decimal Position { get; set; }
    }
}
```

The coresponding table:

Name|Value
----|-----
MinimizeOnClose|true
LastSong.Name|Lorem ipsum
LastSong.Position|3.14

By default the name of the root class is not a part of the generated setting name. You can change this behaviour by adding additional properties to your config. For this purpose create a `Properties` subclass inside your configuration and define the `Name` property. **`SmartConfig`** will use it to prefix setting names. The name must be a valid `C#` identifier. This means any name that is valid for a class name is a valid name:

```cs
[SmartConfig]
static class MusicPlayerConfig
{
    public stati class Properties
    {
        public static string Name => "Player1";
    }
}
```

Name|Value
----|-----
Player1.MinimizeOnClose|true
Player1.LastSong.Name|Lorem ipsum
Player1.LastSong.Position|3.14

In **`SmartConfig`** values are strongly typed so you don't need to worry about converting them into `int`s or `enum`s etc. It already supports the most popular types and `json`. In addition it allows you to validate and constrain them with regula expressions, formats or ranges. To create your own converters see the [Advanced](Advanced) section.
