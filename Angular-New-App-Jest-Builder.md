# 1. Install Jest Builder

## 1.1. Remove Karma

```sh
npm remove karma karma-chrome-launcher karma-coverage-istanbul-reporter karma-jasmine karma-jasmine-html-reporter

rm ./karma.conf.js
rm ./src/test.ts
```

## 1.2. Install Jest Builder

```sh
npm install --save-dev --save-exact jest@24.8.0 @types/jest@24.0.16 @angular-builders/jest@8.0.4
```

### 1.2.1. Edit tsconfig.spec.json

Remove `"types"` and `test.ts`.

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

### 1.2.2. Edit tsconfig.json

Add `"types": ["jest"],`.

```json
{
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",
    "sourceMap": true,
    "declaration": false,
    "downlevelIteration": true,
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

### 1.2.3. Edit angular.json

```json
"architect": {
    // ...
    "test": {
        "builder": "@angular-builders/jest:run",
        "options": {}
    }
}
```

### 1.2.4. Run the tests:

```sh
ng test
```

### 1.2.5. Edit launch.json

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

# 2. Configure vscode-jest extension

## 2.1. Edit settings.json

```json
{
  "jest.pathToJest": "ng test ng-jest-builder"
}
```

## 2.2. Create jest.config.js

```js
module.exports = {
  testMatch: ['<rootDir>/src/app/**/*.spec.ts'],
};
```

## 2.3. Edit launch.json

```json
{
  "type": "node",
  "request": "launch",
  "name": "vscode-jest-tests",
  "program": "${workspaceFolder}/node_modules/@angular/cli/bin/ng",
  "args": ["test", "ng-jest-builder", "--runInBand", "--testPathPattern"],
  "console": "integratedTerminal",
  "internalConsoleOptions": "neverOpen"
}
```
