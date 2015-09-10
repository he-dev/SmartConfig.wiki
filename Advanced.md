This section explains how to use and extend **`SmartConfig`**'s more advanced features:

* [Constraints](#constraints)
* [Custom Keys and Filters](#custom-keys-and-filters)
* [Converters](#converters)

---

## Constraints

Apart from the `Type`, values can be further validated by specifying constraints that are added as attributes to the fields. **`SmartConfig`** comes with:

* `DateTimeFormatAttribute`
* `RangeAttribute`
* `RegularExpression`

By default all settings are mandatory this means you need to specify a value for each setting that you define. If you however decide to create optional settings and use default values if a custom one is not provided use the `OptionalAttribute` so that **`SmartConfig`** won't throw an exeption if it doesn't find it the the data source.

You might want to define some settings that are only valid during run time. For this purpose use the `IgnoreAttribute` that can be applied both to the class as well as to the fields.

## Custom Keys & Filters

It's not always enough to identify a setting only by its name. Sometimes you want to have different setting for different environments or version. **`SmartConfig`** can help you with that too. You can add aditional keys and filters to find the right setting.

You would do it by using a data source that supports this kind of extensions.

By choosing a xml you need to specify additional attributes:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<smartConfig>
  <setting name="MinimizeOnClose" environment="TEST" version="2.1.0">true</setting>
  <setting name="LastSong.Name" environment="TEST" version="2.1.0">Lorem ipsum</setting>
  <setting name="LastSong.Position" environment="TEST" version="2.1.0">3.14</setting>
</smartConfig>
```

In case of a database you just need more columns:

Environment|Version|Name|Value
-----------|-------|----|-----
TEST|1.0.0|MinimizeOnClose|false
TEST|2.1.0|MinimizeOnClose|true
TEST|1.0.0|LastSong.Name|Lorem ipsum
TEST|2.1.0|LastSong.Name|Lorem ipsum dolor
TEST|2.1.0|LastSong.Position|3.14

The last step is to tell **`SmartConfig`** what to do with them by adding `KeyProperties` where you set the name of the key and the filter function. **`SmartConfig`** provides already some popular names via the `KeyNames` class and some filters via the `Filters` class:

```cs
Configuration.LoadSettings(typeof(MusicPlayerConfig), new DbSource<CustomSetting>()
{
	ConnectionString = MusicPlayerAppConfig.ConnectionStrings.MusicPlayerDb,
	SettingsTableName = "MusicPlayerSetting",
	KeyProperties = new Dictionary<string, KeyProperties>()
	{
		{ 
			KeyNames.EnvironmentKeyName, 
			new KeyProperties() 
			{ 
				Value = "TEST", 
				Filter = Filters.FilterByString 
			} 
		},
		{ 
			KeyNames.VersionKeyName, 
			new KeyProperties() 
			{ 
				Value = "2.1.0", 
				Filter = Filters.FilterByVersion 
			} 
		},
	}
});
```

The data source constructor requires a type for a setting. To use custom keys you need to create a new type derived from `Setting` and specify the keys as properties:

```cs
public class CustomSetting : Setting
{
    public string Environment { get; set; }

    public string Version { get; set; }
}
```

If you don't want to or if it is not necessary to specify setting for each key combination you can use an asterisk `*` for default settings if a particular key value is not found:

Environment|Version|Name|Value
-----------|-------|----|-----
TEST|*|MinimizeOnClose|false
TEST|2.1.0|MinimizeOnClose|true

## Converters

As values are serialized to strings they need to be converted into objects. This is the part where converters come in. They provide an interface for de/serializing settings. **`SmartConfig`** already provides converters for some of the most common types. In addition it has one custom converter for complex types that uses `Json` for serialization. For native types and for types supported by your own converter there is no need to do anything because **`SmartConfig`** will pick it based on the type of the field. 

If you want to use a special converter for some field you need to add the `ObjectConverterAttribute`:

```cs
[SmartConfig]
public static class ExampleConfig
{
    [ObjectConverter(typeof(JsonConverter))]
    public static List<int> Numbers;
}
```
