# CI360 Event Inspector

A browser-based prototype for visualizing events emitted by a SAS Customer Intelligence 360 integration.

The page listens for `postMessage` events, parses tracking payloads, displays selected visitor and browser attributes, and keeps the latest events in browser local storage.

## Run locally

Serve the repository with any static web server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. To receive data, the parent or companion page must post messages using the historical payload shape expected by `index.html`.

## Security note

The prototype does not validate message origins and renders received values into HTML. Do not embed it in an untrusted page or use it with production customer data without adding origin checks, input validation, and output escaping.

## Status

Unmaintained 2016 demonstration. Current CI360 event formats may differ.
