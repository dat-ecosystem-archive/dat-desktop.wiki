Our release process is 99% automated, via Travis and [electron-builder](https://github.com/electron-userland/electron-builder). Every time you push a new _passing_ commit to the `master` branch, Travis will build it in the [after_success](https://github.com/datproject/dat-desktop/blob/master/.travis.yml#L21) phase. On success thereof, it will check `dat-desktop`'s [releases](https://github.com/datproject/dat-desktop/releases) and see if there's an _unpublished_ release matching the version number currently set in the `/package.json`. If there is, it will upload the binaries (`.dmg`, `.zip` and `.AppImage`) to it.

This publishing flow is called `onTagOrDraft` and is the default flow of publishing assets with `electron-builder`, as also [advised in their wiki](https://github.com/electron-userland/electron-builder/wiki/Publishing-Artifacts). This flow has the advantage that you get prerelease binaries for every commit - that you can share with your team at will - and to publish the release you simply hit the __publish__ button on the release page on GitHub. It's that easy!

We run OSX and Linux on Travis, giving us the following assets:

- `.dmg`: OSX main release
- `.zip`: OSX release used by the auto updater
- `.AppImage`: *nix compatible release