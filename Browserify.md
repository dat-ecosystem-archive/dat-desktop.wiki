Our [browserify](https://github.com/substack/node-browserify) setup unfortunately is rather complicated, so let's discuss what's going on in this document.

## Why even browserify?

_TODO_

## The code

[lib/browserify.js](https://github.com/datproject/dat-desktop/blob/master/lib/browserify.js)

## Transforms

### [envify](https://npmjs.org/package/envify)

This exposes `process.env` to browserify, as passed to electron itself. This lets us check `process.env.NODE_ENV` for example.

### [sheetify](https://npmjs.org/package/sheetify)

Sheetify is our css bundler. Check it out, it's pretty neat!

## Plugins

### [watchify](https://npmjs.org/package/watchify)

We use watchify while you run the app in development mode, to automatically recreate the bundle when a file changes.