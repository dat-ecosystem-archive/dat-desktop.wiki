Our [browserify](https://github.com/substack/node-browserify) setup unfortunately is rather complicated, so let's discuss what's going on in this document.

## [The code](https://github.com/datproject/dat-desktop/blob/master/lib/browserify.js)

## Why even browserify?

You might be asking yourself: Why even use browserify when with Electron, you can just run and mix browser and node code in the same process? We need it for sheetify, the CSS preprocessor that comes with a lot of neat features exposed in a straightforward interface. Just running everything through browserify though didn’t work, as native modules aren’t meant to be browserified. This is why we added a `postFilter` that tells browserify to only touch our app code and the node_module sheetify.

There was some extra trickery required with overriding `__dirname` and `__filename`, and hopefully this will never break …
 as I currently can’t explain it myself either. If you look at the created `./bundle.js` however and see how paths are resolved, this should make sense.

## Transforms

### [envify](https://npmjs.org/package/envify)

This exposes `process.env` to browserify, as passed to electron itself. This lets us check `process.env.NODE_ENV` for example.

### [sheetify](https://npmjs.org/package/sheetify)

Sheetify is our CSS bundler. Check it out, it’s pretty neat!

## Plugins

### [watchify](https://npmjs.org/package/watchify)

We use watchify while you run the app in development mode, to automatically recreate the bundle when a file changes.