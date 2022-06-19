- [Links](#links)
- [jest-runner-groups](#jest-runner-groups)
  - [TypeScript paths](#typescript-paths)
- [vscode-jest & ngrx/platform](#vscode-jest--ngrxplatform)
    - [settings.json](#settingsjson)
    - [jestGlobalMocks.ts](#jestglobalmocksts)
    - [package.json: Edit transformIgnorePatterns](#packagejson-edit-transformignorepatterns)
- [Tesing Observables](#tesing-observables)

# Links

- [Configuration](https://jestjs.io/docs/configuration)
- [Issues](https://github.com/facebook/jest/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [ChangeLog](https://github.com/facebook/jest/blob/main/CHANGELOG.md)
- [StackOverflow](https://stackoverflow.com/questions/tagged/jestjs)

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

# jest-runner-groups

https://github.com/eugene-manuilov/jest-runner-groups

```bash
npm install --save-dev --save-exact jest-runner-groups
```

Add docblock to spec file.

```ts
// create.emul.spec.ts
/**
 * @group emulator-required
 */
```

Update `jest.config.js`.

```js
module.exports = {
    ...
    runner: "groups"
};
```

package.json scripts

```json
"test-all-emulator": "jest --runInBand --group=emulator-required",
"test-all-no-emulator": "jest --group=-emulator-required",
```

## TypeScript paths

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@app/*": ["src/app/*"]
    }
  }
}
```

```js
// jest.config.js
module.exports = {
  moduleNameMapper: {
    '@app/(.*)': '<rootDir>/src/app/$1',
  },
};
```

# vscode-jest & ngrx/platform

### settings.json

```json
{
  "jest.pathToConfig": "C:\\VSCode\\2019\\git-hub\\platform\\projects\\example-app\\jest.config.js"
}
```

### jestGlobalMocks.ts

```ts
Object.defineProperty(window, 'matchMedia', {
  value: () => ({
    matches: false,
    addListener: () => {},
    removeListener: () => {},
  }),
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

After upgrade Angular to v8: Can't resolve all parameters for Component: (?)

https://github.com/thymikee/jest-preset-angular/issues/288

# Tesing Observables

- https://jestjs.io/docs/asynchronous

```ts
it('should create random name', () => {
  //
});
```

```ts
it('should create random name', async () => {
  //
});
```

```ts
it('xxxx', (done) => {
  (async () => {
    //
  })();
});
```

```ts
it('should get unwrapped snapshot', (done) => {
  (async () => {
    const { angularFirestore } = await setupEmul(rando());
    const stocks = angularFirestore.collection<Stock>('Collection-b');

    await stocks.doc('path-a').set(FAKE_STOCK_DATA);

    const sub = stocks.valueChanges().subscribe((data) => {
      sub.unsubscribe();
      try {
        expect(data.length).toEqual(1);
        expect(data).toEqual([FAKE_STOCK_DATA]);
        angularFirestore.firestore.terminate();
        done();
      } catch (error) {
        angularFirestore.firestore.terminate();
        done(error);
      }
    });
  })();
});
```
