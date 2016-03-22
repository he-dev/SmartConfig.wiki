# Configuration Class

## Methods

### `Load`

Initializes a configuration to <span style="color: red;">load</span>.

> **`configurationType`** ``Type`` - Configuration type to load.

> *`Configuration`* - Configuration to be loaded.

### `WithCustomKey`
Sets custom key's value that is used with custom settings.

> **`name`** `string` - Name of the custom key.

> **`value`** `string` - Value of the custom key.

> *`Configuration`* - Configuration to be loaded.

### `From`
Loads configuration from the specified source.

> **`dataStore`** `IDataStore` - Sets the data store to load the settings from.

> *`void`*

