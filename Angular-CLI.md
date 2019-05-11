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

## https://medium.com/@tomastrajan/6-best-practices-pro-tips-for-angular-cli-better-developer-experience-7b328bc9db81

```sh
npx @angular/cli@next new testAaaa --style=css --routing
```

```sh
ng generate module core
# CREATE src/app/core/core.module.ts (188 bytes)
```

```ts
// core/index.ts
export * from './core.module';
```

```sh
ng generate module shared
# CREATE src/app/shared/shared.module.ts (188 bytes)
```

```ts
// shared/index.ts
export * from './shared.module';
```

### Add prettier

[prettier](prettier)

https://github.com/schuchard/prettier-schematic

```sh
ng add @schuchard/prettier

# Specify the line length that the printer will wrap on (default: 80): 80
# Specify the number of spaces per indentation-level: 2
# Print semicolons at the ends of statements?: y
# Use single quotes instead of double quotes?: y
# Print trailing commas wherever possible when multi-line?: es5
# Add lint-staged for running Prettier against staged files?: y
# Format all Angular Files {js,json,css,md,ts,html,component.html}: y

# CREATE .prettierignore (17 bytes)
# CREATE prettier.config.js (319 bytes)
# UPDATE package.json (1873 bytes)
# UPDATE tslint.json (2025 bytes)
# UPDATE .editorconfig (246 bytes)
```

```sh
ng add @schuchard/prettier --printWidth=80 --tabWidth=2 --semi --arrowParens=always --trailingComma=es5 --singleQuote --lintStaged --formatAllAngularFiles
```

--arrowParens=always
trailingComma: "es5",
singleQuote

### Update `tsconfig.json`

```json
// tsconfig.json
"compilerOptions": {
  "baseUrl": "./",
  "paths": {
     "#app/*": ["src/app/*"],
     "#env/*": ["src/environments/*"]
  },
// ...
}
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
