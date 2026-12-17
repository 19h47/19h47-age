# @19h47/age

> **Deprecated.** No longer maintained.

## Event

```
Age.change
```

## Migration from 1.x

- The UMD build exposes the default export directly: `require('@19h47/age')` and the `Age` global give the class itself, without `.default`.
- The build files are renamed: `dist/main.js` becomes `dist/age.js` (ES module) and `dist/age.umd.cjs` (UMD). Import the package by its name rather than by a file path.
- The package moves from GitHub Packages to npm: drop the `@19h47:registry=https://npm.pkg.github.com` line from the project's `.npmrc`, if any.
