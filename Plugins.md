- [Overview of Known Plugins](#overview-of-known-plugins)
  * [Installation](#installation)
  * [Text substitution plugins](#text-substitution-plugins)
- [Configuration](#configuration)
- [Development](#development)

## Overview of Known Plugins

### Installation

To install any plugin from the tables below, simply run:

```
npm install -g neoman-plugin-[Plugin Name]
```

### Text substitution plugins

| Language | Plugin Name      | Version | Status | Preserves formatting | Notes 
|----------|------------------|---------|--------|----------------------|--------------------------
| [any]    | simple (built-in)| 0.1.0   | stable | Yes                  | Use option `configuration: "simple"`
| [any]    | regex (built-in) | 0.1.0   | stable | Yes                  | Default
| HTML, XML| [xml][1]         | 0.1.0   | usable | No                   |
| JSON     | [json][2]        | 0.1.0   | dev    | Yes                  |

[1]: https://github.com/cdibbs/neoman-plugin-xml
[2]: https://github.com/cdibbs/neoman-plugin-json

## Configuration

For information on how to configure a plugin in your `template.json`, please see [Plugin Configuration](Plugin-Configuration).

## Development

Please take a look at existing plugins, for now. We will try to provide more information as this project evolves.