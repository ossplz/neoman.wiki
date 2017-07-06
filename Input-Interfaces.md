## Contents

- [Prompt](#prompt)
  * [Prompt Options](#prompt-options)
- [Browser](#browser)
  * [Browser Options](#browser-options)
- [Custom](#custom)

Neoman supports three interface types--`prompt`, `browser`, and custom--via the `defaultInterface` attribute. "Custom" must be specified as an object, since it has required options, but the others can be simple strings.

```json
"inputConfig": {
  "defaultInterface": "prompt",
  "define": { "#": "..." }
}
```

```json
"inputConfig": {
  "defaultInterface": {
    "type": "browser",
    "customPage": "path/within/.template.config"
  },
  "define": { "#": "..." }
}
```

## Prompt

As a console tool, Neoman of course defaults to "prompt" which asks questions via stdin on the console. This is the fallback interface, if the `defaultInterface` is not specified, or if either `browser` or `custom` fail in some way.

### Prompt Options
```json
"inputConfig": {
  "defaultInterface": {
     "type": "prompt",
     "#": "TODO ???"
  },
  "define": { "#": "..." }
}
```

## Browser

The `browser` parameter will result in launching an Express.js web server and a configurable browser instance. **TODO** elaborate on browser options.

### Browser Options
```json
"inputConfig": {
  "defaultInterface": {
     "type": "browser",
     "customPage": "my/subpath/and/page.html",
     "preferredBrowsers": ["chrome", "firefox", "... more fallbacks"]
  },
  "define": { "#": "..." }
}
```

For information on how to create a custom input page, please see [[Custom Input Webpage]].

## Custom

Supplying a `custom` object will load a script from the `.template.config/handlers/` folder. Neoman will call the handler with the entire `inputConfig` object, so its up to you whether to use the `define` section.

```json
"inputConfig": {
  "defaultInterface": {
     "type": "custom",
     "handler": "my/subpath/to/handler.js"
  },
  "define": { "#": "... not necessary, if your questions are hard-coded." }
}
```