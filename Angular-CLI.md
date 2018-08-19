# Angular CLI

- [Angular CLI](https://cli.angular.io/)
- [Issues](https://github.com/angular/angular-cli/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)

```bash
npm install -g @angular/cli
```

## Test single spec file

To test home.page.spec.ts:

Edit src\tests.ts.

Change

```ts
const context = require.context("./", true, /\.spec\.ts$/);
```

to

```ts
const context = require.context("./", true, /home.page\.spec\.ts$/);
```
## Test with sourcemaps

`ng test --source-map`
