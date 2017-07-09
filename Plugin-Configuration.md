## Plugin Configuration

The plugin configuration section with the top-level key `configurations` provides a way to identify Neoman plugins to use in file transformations. It lets you specify the files to which a specific plugin applies, as well as provide parameters to that plugin. You may even use the same plugin in multiple configurations. For instance, the xml plugin could be configured for both an `html` and an `xml` section.

```json
    "#": "Optional section to define configurations per file type.",
    "configurations": {
        "#": "Configuration keys should be short but descriptive. ",
        "xml": {
            "files": ["**/config.xml"],
            "parserPlugin": "xml"
        },
        "html": {
            "files": ["**/*.html"],
            "parserPlugin": "xml"
        },
        "json": {
            "files": ["**/*.json"],
            "parserPlugin": "json"
        }
    }
```

The `xml`, `html`, and `json` keys in the above example can then be referenced within the `transform` rules of your configuration using the `configuration` option in those rules.

Additionally, you can omit the `parserPlugin` field and use configuration sections to organize unwieldy globs:

```
    "configurations": {
        "icky_files": {
            "files": ["0131407.data", "01629704.xml"],
            "ignore": ["*.dll", "*.mpg", "**\monstrous.xls"]
        },
```