Welcome to the neoman wiki!

## What is Neoman?

In short, Neoman is an unobtrusive templating engine that follows the Seperation-of-Concerns (SoC) principle of software engineering, facilitating fast template development
cycles, testability (no code broken by the template-making process), and therefore more resilient templates.

## Why does Seperation-of-Concerns matter?

From the perspective of a template engine, a violation of SoC might require altering the project's source and adding PHP-like `<% ... %>` tokens. This practice breaks your project, and results in a tedious development and maintenance cycle wherein you have to run your template, modify and test it, then re-add the `<% ... %>` tags or other decorators.

With Neoman, your template development resources should all reside within a .template.config/ folder, not scattered throughout your project. Token substitution instead uses regular expressions and language-specific parsers.

## But, why template at all?

A developer will often find themself creating the same redundant project structures, project after project, or even within the same project. Such projects might have minor differences, such as namespace and project names, certain variable or configuration presets, or even small differences in the way files are organized. Neoman helps you create drop-in template definitions that can manage these differences. It does so unobtrusively--**there's no need to modify an existing project's source code to turn it into a template.**

#### 

To Do
- Plugins section. Show how to do export in typescript. Naming conventions. Link to html repo. Explain "params" param, baseParams, and pluginConfig. How do plugins fit into the transform flow WRT handlers, regexes, user inputs?

