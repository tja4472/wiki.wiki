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

launch.json

```json
"configurations": [
    {
        "type": "chrome",
        "request": "launch",
        "name": "Launch Chrome",
        "url": "http://localhost:4200",
        "webRoot": "${workspaceFolder}",
        "sourceMapPathOverrides": {
          "*": "${webRoot}/*",
        }
    }
]
```

## VS Code Extensions

- [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)
- [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
