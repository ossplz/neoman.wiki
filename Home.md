1. [What is Neoman?](#what-is-neoman-)
2. [Why does Seperation-of-Concerns matter?](#why-does-seperation-of-concerns-matter-)
3. [But, why template at all?](#but--why-template-at-all-)

## What is Neoman?

In short, Neoman is an unobtrusive templating engine that follows the Seperation-of-Concerns (SoC) principle of software engineering, facilitating fast template development
cycles, testability (no code broken by the template-making process), and therefore more resilient templates.

## Why does Seperation-of-Concerns matter?

From the perspective of a template engine, a violation of SoC might require altering the project's source and littering it with template engine-specific markup. For example, you might have to add PHP-like `<% ... %>` tokens wherever you want to insert user input. This practice breaks your project, and results in a tedious development and maintenance cycle wherein you have to run your template, modify the output, test it, then re-add the `<% ... %>` tags or other decorators. Essentially, you have to remake the template each time you want to change it.

With Neoman, your template configuration resources all reside within a .template.config/ folder, not scattered throughout your project's source code. Token substitution instead uses regular expressions and language-specific parsers.

## But, why template at all?

A developer will often find themself creating the same redundant project structures, project after project, or even within the same project. Such projects might have minor differences, such as namespace and project names, certain variable or configuration presets, or even small differences in the way files are organized. Neoman helps you create drop-in template definitions that can manage these differences. It does so unobtrusively so **there's no need to modify a project's source code to turn it into a template.**

