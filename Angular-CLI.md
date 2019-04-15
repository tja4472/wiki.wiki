- [Angular CLI](https://angular.io/cli)
- [Angular CLI- old](https://cli.angular.io/)
- [Issues](https://github.com/angular/angular-cli/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [Releases](https://github.com/angular/angular-cli/releases)

## Install globally using npm

```sh
npm install -g @angular/cli
```

## Use next version to create a new workspace and an initial Angular app.

```sh
npx @angular/cli@next new sample-project

# Would you like to add Angular routing? (y/N) y
# Which stylesheet format would you like to use? CSS
```

## Disable sharing anonymous usage data

```sh
ng analytics off
```

## Test single spec or suite

`fit` or `fdescribe`

https://jasmine.github.io/api/3.2/global.html#fit

## Test single spec file

To test home.page.spec.ts:

Edit src\tests.ts.

Change

```ts
const context = require.context('./', true, /\.spec\.ts$/);
```

to

```ts
const context = require.context('./', true, /home.page\.spec\.ts$/);
```

## Test with sourcemaps

`ng test --source-map`
