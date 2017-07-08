When using the `browser` [input interface](Input-Interfaces#browser) type, you have the option to supply a `customPage` option. It should be a path relative to `.template.config/` and end in a [something].html file.

```json
"inputConfig": {
  "defaultInterface": {
     "type": "browser",
     "customPage": "my/path/and/page.html"
  },
  "define": { "#": "..." }
}
```

Your page can use Neoman resources to build its input interface, or you start from scratch. Neoman only requires three things of it:

1. It must work and be bug-free. Any Javascript must not crash. If it does, this could disrupt state-sharing via WebSockets ("has the page closed", etc).
2. It must load the [scripts/neoman.js](localhost:3638) file, since this establishes the aforementioned state-sharing.
3. It must POST a JSON object to the "/" (root) endpoint on localhost:3638. The top-level keys in that object will serve as the answer dictionary for the template engine. The request type should be `application/json`.

## Simple example

The following demonstrates a minimum working browser input page. It's pretty boring.

```html
<html>
    <head>
        <title>Your New Project</title>
        <script src='scripts/jquery-3.2.1.min.js'></script>
        <script src='scripts/default.js'></script>
        <script src='scripts/neoman.js'></script>
    </head>
    <body>
        Some witty preface.
        <div id="questions-section">
            <!-- populated by default.js -->
        </div>
        <button type='button' id="submit">Submit</button>
    </body>
</html>
```

Again, you don't have to use `scripts/default.js`, but `scripts/neoman.js` and its jquery dependency are required.

## Loading questions

If using questions from the `template.json` file (rather than hard-coding them), you can load them from `localhost:3638/questions`. The response type will be `application/json`.

## Neoman-originated Events

The neoman.js file creates a number of events to help with integration. If you want to intercept any of these events to prevent their default behaviors, you'll need to `JQuery.bind()` to them and call 'event.preventDefault()'.

Here are the events:
1. "neoman.connected" - Called when the underlying WebSocket's `onopen` event is called.
2. "neoman.disconnected" - A CTRL+C in the console, for example, could trigger this event.
3. "neoman.beforeunload" - Based on browser "beforeunload". preventDefault() can prevent the Neoman console app from aborting in the subsequent neoman.unload event.
4. "neoman.load" - Called at the end of neoman.js's successful initialization.
4. "neoman.unload" - Based on browser unload.
5. "neoman.ws.error" - Stay informed about any connectivity issues with the Neoman Express.js-based web server.
6. "neoman.ws.message" - Messages from Neoman. Not currently used.
