- [What is Neoman?](#what-is-neoman-)
- [Why do you exist? Why should I use Neoman instead of an existing solution?](#why-do-you-exist-why-should-i-use-neoman-instead-of-an-existing-solution)
- [But, why template at all?](#but--why-template-at-all-)
- [Okay, I want to tinker and try this out!](#okay--i-want-to-tinker-and-try-this-out-)

## What is Neoman?

Neoman is a project generator engine that stays out of your way. It takes a high-quality code base you wish to reuse and, with a drop-in configuration folder, turns it into a project template.

More precisely, Neoman follows the [Seperation of Concerns (SoC)][1] principle of software engineering. By keeping your code free of Neoman-specific markup, you achieve faster and more pain-free project generator development cycles, better testability (no code gets broken by the template-making process), and therefore more resilient templates.

## Why do you exist? Why should I use Neoman instead of an existing solution?

Many existing project generators violate the Separation of Concerns principle when they require altering a project's source code and littering it with engine-specific markup. For example, you might have to add PHP-like `<% ... %>` tokens wherever you want to insert user input. This practice breaks your project, and results in tedious development and maintenance cycles in which you have to run your template, modify the output, test it, then re-add the `<%` `%>` tags or other decorators. 

Essentially, you have to remake the template each time you want to change it.

With Neoman, your template configuration resides entirely within a .neoman.config/ folder, not scattered throughout your project's source code. Token substitution instead uses pattern matching via regular expressions and language-specific parsers.

**Note:** This is not to say you can't add `<% ... %>` tokens, if you want. In some cases, that might make sense. If you do, just add a rule like the following to your `transform` section:

```json
"transform": [
   { "subject": "<% MY_TOKEN %>", "with": "{{myUserInput}}", "simple": true }
]
```

## But, why template at all?

Developers often find themselves creating the same, redundant project structures, project after project, or even within the same project. Such projects might have minor differences, such as namespace and project names, certain variable or configuration presets, or even small differences in the way files are organized. Neoman helps you create drop-in template definitions that can manage these differences. It does so unobtrusively so **there's no need to modify a project's source code to turn it into a template.**

## Okay, I want to tinker and try this out!

Great! Please review our [Getting Started](Getting-Started) section, as well as the [Configuration Overview](Configuration-Overview) section for a general idea of how to begin.

[1]: https://stackoverflow.com/questions/98734/what-is-separation-of-concerns
