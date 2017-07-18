## Transform definitions

The `transform` section of your configuration file specifies how to process file content in your template project. Each definition can contain filters unique to itself, or rely on configuration or global file glob filters.

With respect to transform type, specifying a `configuration` from your configuration section can possibly override all other default behaviors for a transform. Our rationale is to grant as much latitude to plugin developers, as possible. Let them outthink us - maybe they'll do it better!

### Regular Expression Transforms (the default)

Barring a configuration override, default behavior for a transform dictates that the `subject` field reads as a regular expression, and `with` an interpolated string. The `with` field has two levels of interpolation. First, double brackets (`{{key}}`) are replaced by user input values, if available. If unavailable, they are left verbatim. Javascript grouping replacements comprise the second level of interpolation.

Consider the following:

```json
"inputConfig": {
    "define": {
        "mykey": "Tell me something?"
    }
},
"transform": [
    { "subject": "(hello)(.*world)", "with": "{{mykey}}\\2" }
]
```

If the string matched by the subject is "hello world", and the user has entered "\1 howdy" in response to "Tell me something?", the following transforms will occur:

1. "{{mykey}}\2" (starting string)
2. "\1 howdy\2" (transformed by input replacement)
3. "hello howdy world" (transformed by regular expression grouping replacement)

The above regular expression transform can also be specified in string-form"

```
"transform": [
    "/(hello)(.*world)/{{mykey}}\\2/"
]
```

### Simple Transforms

If you specify `"simple": true` on your transform, then the `subject` field will not be interpreted, at all. Instead, Neoman will search for it as a simple string, and will only do the first level of interpolation on the `with` field (i.e., the double-curly-bracked `{{key}}` input interpolation).

For example, `"subject": ".*"` will match only the literal string comprised of a period followed by an asterisk.

### Configuration Transforms

The third and final interpolation type specifies a so-called configuration (typically, a plugin configuration) from the `configurations` section to use to augment or replace built-in transform behaviors.

For example, in the following case, a configuration is used which causes the `subject` field to be interpreted as an XPath rather than a regular expression or simple string. 

```json
"transform": [
    { "subject": "html>body table th>span", "with": "{{mytitle}}", "configuration": "xml", "params": { "type": "text" } }
]
"#": "...",
"configurations": {
    "xml": {
        "files": "**/*.html",
        "plugin": "xml"
    }
}
```

## More Examples

The simplest templates might only want to do one regular expression replacement:

```json
    transform: "/my.template.namespace/{{userInputNamespace}}/i",
```

Or, one with a custom handler:

```json
    transform: { "subject": "weird.*", "with": { "handler": "myhandler" } },
```

It can also be an array of a mixture of these, to be applied in order:

```json
   transform: [
       "/my.template.namespace/{{userInputNamespace}}/i",
       { "subject": "weird.*", "with": { "handler": "myhandler" } },
       { "subject": "r[Ee]g[Ee]*x", "with": "Reggie!" },
       { "subject": "non-regex", "with": "a new token", "simple": true }
   ]
```

And each can specify file globs to which it does and does not apply:

```json
       { "subject": "something", "ignore": [ "**/*.md" ], "#": "...", "#": "(btw, this is effectively a comment)" }
```

Or rely on configurations (which can also specify file globs):

```json
       {
         "subject": "h1>span.title",
         "with": "{{title}}",
         "configuration": "xml",
         "params": { "type": "text" }
       }
```

The only required fields in an object replace definition (as opposed to a regex string) are `subject` and `with`.

## Section Specification

In the root of your `template.json`, the `transform` section should conform to `TransformsDefinition`:

```typescript
export interface ITemplate {
    // ...
    replace?: ReplacementsDefinition;
    // ...
}
```

Where `TransformsDefinition` is defined as:

```typescript
export type TransformsDefinition = string | ITransformDefinition | (string | ITransformDefinition)[];

export interface ITransformDefinition extends IReplacementFilter {
    section?: IReplacementFilter;
    subject: string;
    with: string | IWithDefinition;
    simple?: boolean;
    regexFlags?: string;
    params?: any;
}

export interface IReplacementFilter {
    configuration?: string;
    files?: string[];
    ignore?: string[];
}
```