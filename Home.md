Welcome to the neoman wiki!

### Benefits
#### Separation of Concerns (SoC)
Other project template engines require altering the project's source and adding PHP-like <% ... %> tokens. This practice breaks your project, and results in a tedious development and maintenance cycle.

With Neoman, your template development resources should all reside within a .template.config/ folder, not scattered throughout your project. Token substitution instead uses regular expressions and language-specific parsers.

#### 

To Do
- Plugins section. Show how to do export in typescript. Naming conventions. Link to html repo. Explain "params" param, baseParams, and pluginConfig. How do plugins fit into the transform flow WRT handlers, regexes, user inputs?

- Existing plugins status.

| Language | Plugin Name | Version | Status | Preserves formatting |
|----------|-------------|---------|--------|----------------------|
| HTML     | xml         | 0.1.0   | usable | No                   |
| XML      | xml         | 0.1.0   | usable | No                   |
| JSON     | json        | 0.1.0   | usable | Yes                  |

