# Angular CLI

- [Angular CLI](https://angular.io/cli)
- [Angular CLI- old](https://cli.angular.io/)
- [Issues](https://github.com/angular/angular-cli/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [Releases](https://github.com/angular/angular-cli/releases)

```bash
npm install -g @angular/cli
```

## Test single spec or suite

`fit` or `fdescribe`

https://jasmine.github.io/api/3.2/global.html#fit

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
