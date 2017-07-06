The `template.json` file is the heart of a Neoman template. It lies at the root of the `.template.config/` folder. It specifies which files to include in the template, and how to transform them (internally and path-wise). It specifies how and what user input to gather, and how to use the input in transformations. It specifies which, if any, plugins to use for different file types.

## Overview

Here is a simple example:

```
{
    "name": "My Project",
    "description": "My useful project will lead many to triumph.",
    "author": "Noh Body",
    "identity": "myproj",

    "inputConfig": {
        "define": {
            "namespace": "What will the root namespace of your project be?"
        }
    },

    "replace": [
        { "replace": "my.project.namespace", "with": "{{namespace}}" }
    ],

    "#": "Really, you don't need 'files' if you want the 'replace' section to apply to all files",
    "files": ["**/*.ts"],
    "ignore": ["**/crusty_file.bin"]
}
```

Several things to note:
- The `name`, `description`, and `author` fields are purely informational, and help find your template.
- The `identity` field is functional. Use it to specify your template when running: `neoman new [identity]`.
- Comments may appear anywhere in the file, but must be valid JSON. They take the form `"#": "your comment"` in order to stick to the JSON specification. Use arrays to make multi-line comments: `"#": [ "comments" ]`.

## Comprehensive list of first-level fields
[name, description, author, url, classifications, tags](informational-fields), [identity, shortName](#commandline-identifiers), [inputConfig](input-config-section), [replace](replace-section), [filesystemTransforms](filesystem-transforms-section), [files, ignore](files-and-ignore-globs), [configurations](configurations-section).

