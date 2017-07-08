## Transform definitions

The `transform` section of your configuration file specifies how to process file content in your template project. Each definition can contain filters unique to itself, or rely on configuration or global file glob filters.

## Examples

The simplest templates might only want to do one regular expression replacement:

```json
    transform: "/my.template.namespace/{{userInputNamespace}}/i",
```

Or, one with a custom handler:

```json
    transform: { "subject": "weird.*", "with": { "handler": "myhandler" } },
```

It can also be an array of a mixture of these:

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

## Specification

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