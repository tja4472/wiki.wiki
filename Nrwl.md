- [Websites](#websites)
- [Install Nx globally](#install-nx-globally)
- [Migrating to the latest Nx version](#migrating-to-the-latest-nx-version)
  - [1: Updating dependencies and generating migrations](#1-updating-dependencies-and-generating-migrations)
  - [2: Install the packages](#2-install-the-packages)
  - [3: Running migrations](#3-running-migrations)
- [Create workspace with an Angular app](#create-workspace-with-an-angular-app)
- [Testing](#testing)
  - [Test all](#test-all)
  - [jest-runner-groups](#jest-runner-groups)
- [Add Firebase emulators](#add-firebase-emulators)
  - [Install firebase-tools](#install-firebase-tools)
  - [Root folder](#root-folder)
    - [.firebaserc](#firebaserc)
    - [firebase.json](#firebasejson)
    - [.gitignore](#gitignore)
    - [package.json](#packagejson)
- [Firebase Notes](#firebase-notes)
- [@nxtend/firebase](#nxtendfirebase)
- [cypress-firebase](#cypress-firebase)
- [aaaaa](#aaaaa)
  - [Using real Firebase projects.](#using-real-firebase-projects)
  - [Using real firebase projects with emulators.](#using-real-firebase-projects-with-emulators)
  - [Using demo projects with emulators.](#using-demo-projects-with-emulators)
- [Serve my-app](#serve-my-app)
- [Test my-app](#test-my-app)
- [Run e2e on my-app](#run-e2e-on-my-app)
  - [The equivalent of Cypress open](#the-equivalent-of-cypress-open)
  - [The equivalent of Cypress run](#the-equivalent-of-cypress-run)
- [Add library](#add-library)
  - [Test](#test)
  - [Test single file](#test-single-file)
  - [Test and watch single file](#test-and-watch-single-file)
  - [Use](#use)
- [Add a Component to Library](#add-a-component-to-library)
- [Add a Service to Library](#add-a-service-to-library)
- [vscode-references-test](#vscode-references-test)
  - [Install Nx globally](#install-nx-globally-1)
  - [Create workspace with an Angular app](#create-workspace-with-an-angular-app-1)
  - [Change folder](#change-folder)
  - [Add library](#add-library-1)
  - [Add data.ts](#add-datats)
  - [Update index.ts](#update-indexts)
  - [Update app.module.ts](#update-appmodulets)
  - [Update app.component.ts](#update-appcomponentts)

# Websites

- https://nx.dev/
- https://github.com/nrwl/nx
- https://github.com/nrwl/nx-examples

# Install Nx globally

```sh
npm install nx --global
```

# Migrating to the latest Nx version

## 1: Updating dependencies and generating migrations

```bash
nx migrate latest
```

## 2: Install the packages

```bash
npm install
```

## 3: Running migrations

```bash
nx migrate --run-migrations
```

# Create workspace with an Angular app

```sh
npx create-nx-workspace@latest myWorkspace --preset angular --appName "myApp" --style "css" --nx-cloud false
```

# Testing

## Test all

```bash
nx run-many --all --target=test
```

## jest-runner-groups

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

Update `jest.config.js` in `apps` & `libs` folders:

- `apps > my-angular-app`
- `libs > my-library`

```js
module.exports = {
    ...
    runner: "groups"
};
```

package.json scripts

```json
"test-all-emulator": "nx run-many --all --target=test --runInBand --group=emulator-required",
"test-all-no-emulator": "nx run-many --all --target=test --group=-emulator-required",
```

# Add Firebase emulators

## Install firebase-tools

```sh
npm install --save-dev --save-exact firebase-tools
```

## Root folder

### .firebaserc

```json
{}
```

### firebase.json

```json
{
  "emulators": {
    "auth": {
      "port": 9099
    },
    "firestore": {
      "port": 8080
    },
    "ui": {
      "enabled": true
    }
  }
}
```

### .gitignore

```
# Firebase
firebase-debug.log
firestore-debug.log
ui-debug.log
```

### package.json

```json
"scripts": {
    "npm run firebase -- --version": "",
    "firebase": "firebase",
    "emulators:start-demo": "firebase emulators:start --project demo-1"
 }

```

# Firebase Notes

- https://github.com/nxtend-team/nxtend/tree/main/packages/firebase
- [Allow development of Firebase Cloud Functions](https://github.com/nrwl/nx/issues/836)
- https://github.com/simondotm/nx-firebase

# @nxtend/firebase

https://nxtend.dev/docs/firebase/getting-started
npm --global install firebase-tools
npm install --save-dev --save-exact @nxtend/firebase
nx generate @nxtend/firebase:firebase-project
nx run my-app:firebase --cmd init
Don't select project if using demo-\* project.

nx run my-app:firebase --cmd="emulators:start --project=demo-a"

https://github.com/firebase/firebase-tools/issues/3549#issuecomment-874008452
For now with demo-\* projects you should put the project ID in the following places:

The --project flag when you start the emulators
In your initializeApp calls

# cypress-firebase

1. https://github.com/prescottprue/cypress-firebase
1. Install `cypress-firebase` and `firebase-admin`.

   ```sh
   npm install --save-dev --save-exact cypress-firebase firebase-admin
   ```

1. blah
   ```ts
   aaa;
   ```

# aaaaa

https://firebase.google.com/docs/emulator-suite/connect_auth

There are 3 scenarios when testing with Cypress:

Run npm scripts:

1. Using real Firebase projects.

   1. start
   1. cypress:open

1. Using real firebase projects with emulators.

   1. emulators:start-real
   1. start:start:emulator-real
   1. cypress:emulate-real

1. Using demo projects with emulators.
   1. emulators:start-demo
   1. start:emulator-demo
   1. cypress:emulate-demo

## Using real Firebase projects.

serviceAccount.json

```json
{
  "type": "service_account",
  "project_id": "Real Firebase project id"
  // Other stuff.
}
```

## Using real firebase projects with emulators.

serviceAccount.json

```json
{
  "type": "service_account",
  "project_id": "Real Firebase project id"
  // Other stuff.
}
```

## Using demo projects with emulators.

cypress > support > commands.ts

```ts
const fbInstance = firebase.initializeApp({
  apiKey: 'demo-1-key',
  projectId: 'demo-1',
});
```

package.json

```json
  "scripts": {
    "emulators:start-demo": "firebase emulators:start --only firestore,auth --project demo-1",
    "start:emulator": "ng serve --configuration=emulator",
     "cy:emulate": "cross-env FIRESTORE_EMULATOR_HOST=\"localhost:8080\" FIREBASE_AUTH_EMULATOR_HOST=\"localhost:9099\" npm run cy:open",
  }
```

# Serve my-app

```sh
npm run nx -- serve my-app
```

# Test my-app

```sh
npm run nx -- test my-app
```

# Run e2e on my-app

## The equivalent of Cypress open

Shows test runner.

```sh
npm run nx -- e2e my-app-e2e --watch
```

## The equivalent of Cypress run

Saves video of tests in `dist\cypress\apps\my-app-e2e\videos`.

```sh
npm run nx -- e2e my-app-e2e
```

# Add library

```bash
nx generate @nrwl/angular:library --name=myLibrary --style=css
```

## Test

```bash
npm run nx test my-library
```

## Test single file

```sh
npm run nx test my-library -- --testFile firestore.rules.spec.ts
```

## Test and watch single file

```sh
npm run nx test my-library -- --testFile firestore.rules.spec.ts --watch
```

## Use

To use import `MyLibraryModule` into app.module.ts

```ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';

import { MyLibraryModule } from '@my-workspace/my-library';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, MyLibraryModule],
  providers: [],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

# Add a Component to Library

```sh
npm run nx -- generate @schematics/angular:component --name=myComponent --project=my-library --export
```

- Add to `app.component.html` after `<header>`

  ```html
  <my-workspace-my-component></my-workspace-my-component>
  ```

- Update `app.component.spec.ts`

  ```ts
  import { MyLibraryModule } from '@my-workspace/my-library';

  describe('AppComponent', () => {
    beforeEach(async(() => {
      TestBed.configureTestingModule({
        declarations: [AppComponent],
        imports: [MyLibraryModule],
      }).compileComponents();
    }));
    // ...
  });
  ```

# Add a Service to Library

```bash
nx generate @schematics/angular:service --name=myService --project=my-library
```

- Edit libs/my-library/src/index.ts. Add export from service.

```ts
export * from './lib/my-service.service';
```

To use

```ts
import { MyServiceService } from '@my-workspace/my-library';
```

# vscode-references-test

- https://github.com/tja4472/vscode-references-test

## Install Nx globally

```bash
npm install nx --global
```

## Create workspace with an Angular app

```bash
npx create-nx-workspace@latest myWorkspaceVscode --preset angular --appName "vscode-references-test" --style "css" --nx-cloud false
```

## Change folder

```bash
cd my-workspace-vscode
```

## Add library

```bash
nx generate @nrwl/angular:library --name=myLibrary
```

## Add data.ts

libs>my-library>src>lib

```ts
export interface Todo {
  title: string;
}
```

## Update index.ts

libs>my-library>src>lib

```ts
export * from './lib/my-library.module';
export * from './lib/data';
```

## Update app.module.ts

```ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';
import { NxWelcomeComponent } from './nx-welcome.component';

import { MyLibraryModule } from '@my-workspace-vscode/my-library';

@NgModule({
  declarations: [AppComponent, NxWelcomeComponent],
  imports: [BrowserModule, MyLibraryModule],
  providers: [],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

## Update app.component.ts

```ts
import { Component } from '@angular/core';
import { Todo } from '@my-workspace-vscode/my-library';

@Component({
  selector: 'my-workspace-vscode-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css'],
})
export class AppComponent {
  title = 'vscode-references-test';

  todos: Todo[] = [{ title: 'Todo 1' }, { title: 'Todo 2' }];
}
```

- Open workspace with vscode with no editors open.
- Open libs>my-library>src>lib>data.ts.
- Right click on `Todo` and select 'Find All References'.
- Notice that `app.component.ts` is not in the results.

Cannot find all references to shared lib's interfaces in VS Code
https://github.com/nrwl/nx/issues/3106
