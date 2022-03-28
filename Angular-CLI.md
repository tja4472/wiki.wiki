- [Angular CLI](https://angular.io/cli)
- [Angular CLI- old](https://cli.angular.io/)
- [Issues](https://github.com/angular/angular-cli/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [Releases](https://github.com/angular/angular-cli/releases)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/angular-cli?tab=Active)

# Install globally using npm

```sh
npm install -g @angular/cli
```

# Create empty workspace

- https://angular.io/cli/new

```sh
ng new my-workspace --create-application false
```

# Generate application

- https://angular.io/cli/generate#application-command
- Change to my-workspace folder.

```sh
ng generate application my-project --style=css --routing
```

## Differences

- [Angular CLI diff](https://github.com/cexbrayat/angular-cli-diff)
- [8.2.2 - 8.3.0](https://github.com/cexbrayat/angular-cli-diff/compare/8.2.2...8.3.0)
- [9.0.0 - 9.0.5](https://github.com/cexbrayat/angular-cli-diff/compare/9.0.0...9.0.5)

## Use next version to create a new workspace and an initial Angular app.

https://angular.io/cli/add

```sh
npx @angular/cli@next new sample-project

# Would you like to add Angular routing? (y/N) y
# Which stylesheet format would you like to use? CSS
```

```sh
npx @angular/cli@8.3.0-next.0 new sample-project

# Would you like to add Angular routing? Yes
# Which stylesheet format would you like to use? CSS
```

## Building with Bazel

https://angular.io/guide/bazel

failed to run ng build with Bazel's opt-in preview on windows 10 1903

https://github.com/angular/angular/issues/31241

https://www.msys2.org/

Did you add the MSYS bin path into PATH and set BAZEL_SH environment variable?

set PATH=C:\msys64\usr\bin;%PATH%
set BAZEL_SH=C:\msys64\usr\bin\bash.exe

- delete C:\Users\Tim_bazel_Tim

```sh
npm install -g @angular/bazel
ng new bazel1 --collection=@angular/bazel --style=css --routing
ng build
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
