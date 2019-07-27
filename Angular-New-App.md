## 1. Create new Angular App

```sh
ng new ng-app-a --style=css --routing
```

## 2. Add Prettier

- https://github.com/prettier/prettier
- https://github.com/schuchard/prettier-schematic

```sh
ng add @schuchard/prettier --printWidth=80 --tabWidth=2 --semi --arrowParens=always --trailingComma=es5 --singleQuote --lintStaged --formatAllAngularFiles
```

## 3. Debug - Launch Chrome configuration

### 3.1 Edit launch.json

```json
"configurations": [
  {
    "type": "chrome",
    "request": "launch",
    "name": "Launch Chrome",
    "url": "http://localhost:4200",
    "webRoot": "${workspaceFolder}",
    "sourceMapPathOverrides": {
      "*": "${webRoot}/*"
    },

    // Set port to avoid 'Cannot connect to runtime process, timeout after 10000 ms' error
    "port": 4000
    // "trace": "verbose",
  }
]
```

## 4. Add Jest Builder

https://github.com/meltedspark/angular-builders/tree/master/packages/jest

### 4.1 Remove Karma

```sh
npm remove karma karma-chrome-launcher karma-coverage-istanbul-reporter karma-jasmine karma-jasmine-html-reporter

rm ./karma.conf.js
rm ./src/test.ts
```

### 4.2 Add Jest Builder

```sh
npm i -D jest @types/jest @angular-builders/jest
```

### 4.3 Edit tsconfig.spec.json

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "./out-tsc/spec"
  },
  "files": ["src/polyfills.ts"],
  "include": ["src/**/*.spec.ts", "src/**/*.d.ts"]
}
```

### 4.4 Edit tsconfig.json

```json
{
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",
    "sourceMap": true,
    "declaration": false,
    "downlevelIteration": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "module": "esnext",
    "moduleResolution": "node",
    "importHelpers": true,
    "target": "es2015",
    "typeRoots": ["node_modules/@types"],
    "types": ["jest"],
    "lib": ["es2018", "dom"]
  }
}
```

### 4.5 Edit angular.json

```json
"architect": {
    // ...
    "test": {
        "builder": "@angular-builders/jest:run",
        "options": {}
    }
}
```

### 4.6 Run the tests:

```sh
ng test
```

### 4.7 Edit launch.json

```json
{
    "name": "Debug Jest Tests",
    "type": "node",
    "request": "launch",
    "runtimeArgs": [
      "--inspect-brk",
      "${workspaceRoot}/node_modules/@angular/cli/bin/ng",
      "test",
      "--runInBand",
      "--no-cache",
      "--env=jsdom"
    ],
    "console": "integratedTerminal",
    "internalConsoleOptions": "neverOpen",
    "port": 9229
},
```

# 5 Configure vscode-jest extension

## 5.1 Edit settings.json

```json
{
  "jest.pathToJest": "ng test ng-jest-builder"
}
```

### 5.2 Create jest.config.js

```js
module.exports = {
  testMatch: ['<rootDir>/src/app/**/*.spec.ts'],
};
```

## VS Code Extensions

- [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)
- [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)
- [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
