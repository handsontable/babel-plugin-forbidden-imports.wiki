> :bulb: Note that babel-plugin-forbidden-imports always uses three-segment version numbers: `0.11.0`, `0.11.1`, `0.12.0`, etc.  
For beta releases, we use `0.11.0-beta1`, `0.11.0-beta2`, etc.

To release a new version of babel-plugin-forbidden-imports:

1) Put all changes you consider ready for release to `develop` branch.

2) Make sure that you've installed the newest modules' versions. You can do so by updating modules via `yarn upgrade-interactive`.

3) Make sure that you are logged as a valid user by typing:
```bash
npm whoami
```
If you are logged then you can generate the release.

4) Generate new release:
```bash
npm run release
```

5) Publishing to npm:
```bash
npm publish
```

6) Make sure the branches `master`, `develop` and [npmjs](https://www.npmjs.com/package/babel-plugin-forbidden-imports) are all updated with the latest version.

7) Update the release notes at https://github.com/handsontable/babel-plugin-forbidden-imports/releases.