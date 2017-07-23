- [What is Neoman?](#what-is-neoman-)
- [Why does Seperation-of-Concerns matter?](#why-does-seperation-of-concerns-matter-)
- [But, why template at all?](#but--why-template-at-all-)
- [Okay, I want to tinker and try this out!](#okay--i-want-to-tinker-and-try-this-out-)

## What is Neoman?

In short, Neoman is an unobtrusive, stack-independent templating engine that follows the Seperation-of-Concerns (SoC) principle of software engineering, facilitating fast template development cycles, testability (no code broken by the template-making process), and therefore more resilient templates.

## Why does Seperation-of-Concerns matter?

From the perspective of a template engine, a violation of SoC might require altering the project's source and littering it with template-engine-specific markup. For example, you might have to add PHP-like `<% ... %>` tokens wherever you want to insert user input. This practice breaks your project, and results in tedious development and maintenance cycles in which you have to run your template, modify the output, test it, then re-add the `<%` `%>` tags or other decorators. 

Essentially, you have to remake the template each time you want to change it.

With Neoman, your template configuration resides entirely within a .neoman.config/ folder, not scattered throughout your project's source code. Token substitution instead uses regular expressions and language-specific parsers.

**Note:** This is not to say you can't add `<% ... %>` tokens, if you want. In some cases, that might make sense. If you do, just add a rule like the following to your `transform` section:

```json
"transform": [
   { "subject": "<% MY_TOKEN %>", "with": "{{myUserInput}}", "simple": true }
]
```

## But, why template at all?

A developer will often find themself creating the same, redundant project structures, project after project, or even within the same project. Such projects might have minor differences, such as namespace and project names, certain variable or configuration presets, or even small differences in the way files are organized. Neoman helps you create drop-in template definitions that can manage these differences. It does so unobtrusively so **there's no need to modify a project's source code to turn it into a template.**

## Okay, I want to tinker and try this out!

Great! Please review our [Getting Started](Getting-Started) section, as well as the [Configuration Overview](Configuration-Overview) section for a general idea of how to begin.
