## Overview of Known Plugins

### Installation

To install any plugin from the tables below, simply run:

```
npm install -g neoman-plugin-[Plugin Name]
```

### Text substitution plugins

| Language | Plugin Name      | Version | Status | Preserves formatting | Notes 
|----------|------------------|---------|--------|----------------------|--------------------------
| [any]    | simple (built-in)| 0.1.0   | stable | Yes                  | Use option `simple: true`
| [any]    | regex (built-in) | 0.1.0   | stable | Yes                  | 
| HTML, XML| [xml][1]         | 0.1.0   | usable | No                   |
| JSON     | [json][2]        | 0.1.0   | dev    | Yes                  |

[1]: https://github.com/cdibbs/neoman-plugin-xml
[2]: https://github.com/cdibbs/neoman-plugin-json