Welcome to the SmartConfig!

**SmartConfig** is a simple to use configuration utility that can save you hours developing configurations over and over again. It is easily set-up and ready to use. Currently it can read two most popular sources which are the app.config file and a SQL Server database. SmartConfig has two dependencies: Newtonsoft.JSON and Entity Framework.

It is available as a NuGet package.

Features:
- Strongly typed values.
- Supports the most common types: value types, JSON, XML, colors, enums, DateTime, string.
- Value validation (on load and on update).
- Optional and nullable values.
- Multiple environments when using a database. Yan specify different values for different environments.
- Versioning when using a database. You can specify different version for each value so that you can still run an older version of you application.
- Multiple configurations when using a database.
- Multiple data sources: app.config (read-only) (connectionsStrings & appSettings), SQL database (read-write)
- Extendibility. You can write your own data source and value converters.

Examples:

	[SmartConfig(Name = "ExampleApp", Version = "1.0.0")]
	static class ExampleDbConfig
	{
		[Optional]
		public static string Welcome;

		public static class Colors
		{
			public static Color FontColor;
		}
	}

A configuration is simple static class with static fields and/or nested classes inside. The names of the fields and nested classes are used to build keys (e.g. ExampleApp.Colors.FontColor). The types of the fields are used to validate the values.

If you provide a name for the SmartConfig it will become a part of the key and thus allows to group settings by configuration if there is more the one.

...[in construction]




