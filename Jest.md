- https://jestjs.io/en/
- https://github.com/jest-community/vscode-jest
- https://github.com/thymikee/jest-preset-angular

```sh
npx jest --testPathPattern=sign-in-form.component.spec.ts
```
```sh
npx jest --testPathPattern=sign-in-form.component.spec.ts --watch
```
```sh
npx jest --testNamePattern='Sign In Page'
```
```sh
npx jest --clearCache
```

### jestGlobalMocks.ts

```ts
Object.defineProperty(window, "matchMedia", {
  value: () => ({
    matches: false,
    addListener: () => {},
    removeListener: () => {}
  })
});
```

### package.json: Edit transformIgnorePatterns

```json
  "jest": {
    "preset": "jest-preset-angular",
    "setupTestFrameworkScriptFile": "<rootDir>/src/setupJest.ts",
    "moduleNameMapper": {
      "^@app/(.*)": "<rootDir>/src/app/$1"
    },
    "transformIgnorePatterns": ["<rootDir>/node_modules/(?!@ngrx|@ionic-native|@ionic).+(js|jsx)$"]
  }
```
