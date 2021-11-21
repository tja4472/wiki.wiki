Welcome to the wiki wiki!

[This Wiki](https://github.com/tja4472/wiki/wiki)

```sh
yarn install --network-timeout 999999
yarn cache clean
yarn cache dir
```

```bash
npx ng update
```

```bash
npx ng update @angular/cli
```

```bash
npm ls --depth=0
```

To push a single tag:

```bash
git push origin <tag_name>
```

https://support.microsoft.com/en-us/topic/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e

1. DISM.exe /Online /Cleanup-image /Restorehealth
1. sfc /scannow

# Windows & Ubuntu

https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration

```sh
git config --global --list
```

Windows

```sh
git config --global core.autocrlf true
```

Ubuntu

```sh
git config --global core.autocrlf input
```

# Remove folder from tracking

- `git rm --cached src/environments/ -r`

# TSLint

- `/* tslint:disable */`
- `// tslint:disable:no-submodule-imports`

# Cypress

- https://www.cypress.io/
- https://github.com/cypress-io/cypress
- https://github.com/cypress-io/cypress-realworld-app

# Jest

- https://github.com/thymikee/jest-preset-angular
- https://github.com/just-jeb/angular-builders/tree/master/packages/jest

# Others

- [TypeScript](https://www.typescriptlang.org/)
- https://www.smashingmagazine.com/articles/
- https://github.com/prettier/prettier
- https://github.com/prettier/prettier-vscode
- https://nodejs.org/en/
- https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/node
- [Nrwl Nx](https://nrwl.io/nx)
- https://github.com/nrwl/nx-examples
- https://stackblitz.com/edit/angular-nx-ngrx-facade-demo
- https://github.com/nrwl/angular-console
- https://github.com/alexjoverm/tslint-config-prettier
- https://indepth.dev/

- https://vsavkin.com/functional-typescript-316f0e003dc6
- https://github.com/johnpapa/angular-ngrx-data
- https://material.angular.io/
- https://github.com/tomastrajan/angular-ngrx-material-starter

- https://www.regular-expressions.info/tutorial.html
- https://gitforwindows.org/
- https://www.protractortest.org/
- https://sites.google.com/a/chromium.org/chromedriver/downloads
- https://toddmotto.com/ngrx-store-testing-actions
- https://github.com/bazelbuild/bazel
- https://itnext.io/
- https://github.com/AnthonyNahas/ngx-auth-firebaseui
- https://github.com/coreybutler/nvm-windows
- https://effectivetypescript.com/

## Inspect the value of an object in your Angular components

```html
<pre>{{ user | json }}</pre>

<pre>{{ user$ | async | json }}</pre>
```

```html
<pre>
Form Value: {{ loginForm.value | json }}
</pre>
```

```
Form Value: {
  "username": "",
  "password": ""
}
```

## Tell git to ignore all files and folders in a folder

Add file `.gitignore` containing

```sh
# Ignore all files and folders except .gitignore
*
*/
!.gitignore
```

- https://github.com/nodejs/node-gyp
  Requires Python 2.7
- https://github.com/felixrieseberg/windows-build-tools
