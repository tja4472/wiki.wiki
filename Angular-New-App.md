# 1. References

- https://github.com/prettier/prettier
- https://github.com/meltedspark/angular-builders/tree/master/packages/jest
- https://github.com/thymikee/jest-preset-angular
- https://github.com/typicode/husky
- https://github.com/okonet/lint-staged

# 2. VS Code Extensions

- [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)
- [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)
- [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

# 3. Core

## 3.1. Create new Angular App

```sh
ng new ng-app-a --style=css --routing --strict
```

## 3.2. Install Prettier

### 3.2.1. Install

```sh
npm install --save-dev --save-exact prettier@1.18.2
```

### 3.2.2. Edit package.json

```json
"scripts": {
  // ...
  "prettier": "prettier --write \"**/*.{js,json,css,scss,less,md,ts,html,component.html}\"",
  // ...
},
```

### 3.2.3. Add prettier.config.js

```js
module.exports = {
  printWidth: 80,
  tabWidth: 2,
  useTabs: false,
  semi: true,
  singleQuote: true,
  trailingComma: 'es5',
  bracketSpacing: true,
  jsxBracketSameLine: false,
  arrowParens: 'always',
  rangeStart: 0,
  rangeEnd: Infinity,
  requirePragma: false,
  insertPragma: false,
  proseWrap: 'preserve',
};
```

### 3.2.4. Add .prettierignore

```
package.json
dist
```

## 3.3. Install husky & lint-staged

### 3.3.1. Edit package.json

```json
{
  "devDependencies": {
    // ...
    "husky": "3.0.5",
    // ...
    "lint-staged": "9.2.5"
    // ...
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged"
    }
  },
  "lint-staged": {
    "*.{js,json,css,scss,less,md,ts,html,component.html}": [
      "prettier --write",
      "git add"
    ]
  }
}
```

### 3.3.2. Install

```sh
npm install
```

## 3.4. Add Launch Chrome configuration

### 3.4.1 Edit launch.json

```json
"configurations": [
  {
    "type": "chrome",
    "request": "launch",
    "name": "Launch Chrome",
    "url": "http://localhost:4200",
    "webRoot": "${workspaceFolder}",

    // Set port to avoid 'Cannot connect to runtime process, timeout after 10000 ms' error
    "port": 4000
    // "trace": "verbose",
  }
]
```

## 3.5. Update tslint

### 3.5.1. Update package.json

```json
"devDependencies": {
  // ...
  "tslint": "5.19.0",
  // ...
},
```

### 3.5.2. Update tslint.json

#### 3.5.2.1 Update ordered-imports

```json
"ordered-imports": [
  true,
  {
    "import-sources-order": "case-insensitive",
    "module-source-path": "full",
    "named-imports-order": "case-insensitive",
    "grouped-imports": true,
    "groups": [
      { "match": "^@angular/(?!fire)", "order": 10 },
      { "match": "^@angular/fire", "order": 20 },
      { "match": "^@ionic", "order": 30 },
      { "match": "^@ngrx", "order": 40 },
      { "match": "^rxjs", "order": 45 },
      { "match": "^@app", "order": 50 },
      { "match": "^@env", "order": 60 },
      { "name": "parent_dir", "match": "^[.][.]", "order": 70 },
      { "name": "current dir", "match": "^[.]", "order": 80 },
      { "match": null, "order": 90 }
    ]
  }
]
```

#### 3.5.2.2 Remove `no-use-before-declare`

### 3.5.3. Install tslint-config-prettier

#### 3.5.3.1. Install

```sh
npm install --save-dev --save-exact tslint-config-prettier@1.18.0
```

#### 3.5.3.1. Update tslint.json

```json
{
  "extends": ["tslint:recommended", "tslint-config-prettier"]
  // ...
}
```

#### 3.5.3.2. Update package.json

```json
"scripts": {
  // ...
  "tslint-check": "tslint-config-prettier-check ./tslint.json"
},
```
