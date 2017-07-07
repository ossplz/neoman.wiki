## Replacement definitions

The `replace` section of your configuration file specifies how to process your template project's files. Each definition can contain filters unique to itself, or rely on configuration or global file glob filters.

## Examples

The simplest templates might only want to do one regular expression replacement:

```json
    replace: "/my.template.namespace/{{userInputNamespace}}/i",
```

Or, one with a custom handler:

```json
    replace: { "replace": "weird.*", "with": { "handler": "myhandler" } },
```

It can also be an array of a mixture of these:

```json
   replace: [
       "/my.template.namespace/{{userInputNamespace}}/i",
       { "replace": "weird.*", "with": { "handler": "myhandler" } },
       { "replace": "r[Ee]g[Ee]*x", "with": "Reggie!" },
       { "replace": "non-regex", "with": "a new token", "simple": true }
   ]
```

And each can specify file globs to which it does and does not apply:

```json
       { "replace": "something", "ignore": [ "**/*.md" ], "#": "...", "#": "(btw, this is effectively a comment)" }
```

Or rely on configurations (which can also specify file globs):

```json
       {
         "replace": "h1>span.title",
         "with": "{{title}}",
         "configuration": "xml",
         "params": { "type": "text" }
       }
```

The only required fields in an object replace definition (as opposed to a regex string) are `replace` and `with`.

## Specification

In the root of your `template.json`, the `replace` section should conform to `ReplacementsDefinition`:

```typescript
export interface ITemplate {
    // ...
    replace?: ReplacementsDefinition;
    // ...
}
```

Where `ReplacementsDefinition` is defined as:

```typescript
export type ReplacementsDefinition = string | IReplacementDefinition | IReplacementDefinition[];

export interface IReplacementDefinition extends IReplacementFilter {
    section?: IReplacementFilter;
    replace: (string | IReplacementDefinition)[];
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