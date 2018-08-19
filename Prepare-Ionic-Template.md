### 1. Create Ionic Angular v4+ project

`ionic start <project-name> sidemenu --type=angular`

#### 1.1 Update Angular

`ng update`

#### 1.2 Add PWA

`ng add @angular/pwa`

#### 1.3 Remove @ionic-native

- app.component.ts
- app.module.ts

#### 1.4 Update Ionic

`npm outdated`

#### 1.5 Update @angular-devkit

`npm outdated`

### 2. Install prettier

`npm install --save-dev --save-exact prettier`

### 3. Create .prettierrc file

```json
{
  "singleQuote": true,
  "trailingComma": "es5",
  "requirePragma": false,
  "arrowParens": "always"
}
```

### 4. Install tslint-config-prettier

`npm install --save-dev --save-exact tslint-config-prettier`

### 5. Add scripts to package.json

```json
"lint": "ng lint || ECHO .",
"e2e": "ng e2e",
"prettier:list": "prettier --list-different \"./{e2e,src}/**/*.{scss,ts}\" || ECHO .",
"prettier:write": "prettier --write \"./{e2e,src}/**/*.{scss,ts}\"",
"tslint-check": "tslint-config-prettier-check ./tslint.json"  
```
### 6. Update launch.json

```json
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "ng serve",
            "url": "http://localhost:4200/#",
            "webRoot": "${workspaceRoot}"
        },
        {
            "type": "chrome",
            "request": "launch",
            "name": "ng test",
            "url": "http://localhost:9876/debug.html",
            "webRoot": "${workspaceRoot}"
        } 
```

### 6. Update tslint.json

```json
{
  "rulesDirectory": ["node_modules/codelyzer"],
  "extends": ["tslint:latest", "tslint-config-prettier"],
  "rules": {
    // codelyzer
    // "component-selector": [true, "element", "tja", "kebab-case"],
    //
    // tslint
    "no-console": false,
    // "no-submodule-imports": [
    //  true,
    //  "rxjs",
    //  "@angular/platform-browser",
    //  "@angular/core/testing",
    //  "@angular/router/testing",
    //  "@ionic-native"
    // ],
    //
    // tslint: Rules to remove errors from initial template
    // To be removed in due course.
    "ordered-imports": false,
    "object-literal-sort-keys": false,
    "one-variable-per-declaration": false,
    "member-access": false,
    "member-ordering": false,
    "no-empty": false,
    "jsdoc-format": false,
    "no-submodule-imports": false,
    "no-implicit-dependencies": false
  }
}
```

### 7. Enable Typescript path mapping

https://www.typescriptlang.org/docs/handbook/module-resolution.html#path-mapping

Edit tsconfig.json

```json
"compilerOptions": {
    "baseUrl": "src",
    "paths": {
      "@app/*": ["app/*"],
      "@components/*": ["app/components/*"],
    },
}
```

So can now

```ts
import * as fromHomePageActions from "@app/home/actions/home-page.actions";
```

### 7. Fix versions in package.json

`npm ls --depth=0`

### 8. Format files

`npm run prettier:write`

### 9. Lint Files

`npm run lint`

### 10. NgRx

```json
"dependencies": {
  "@ngrx/effects": "6.1.0",
  "@ngrx/entity": "6.1.0",
  "@ngrx/router-store": "6.1.0",
  "@ngrx/store": "6.1.0",
  "@ngrx/store-devtools": "6.1.0",
},
"devDependencies": {
  "@ngrx/schematics": "6.1.0",
}
```

### 11. Remove environments folder from git

Remove environments folder from git but NOT local

```sh
git rm -r --cached src/environments
```

Edit .gitignore

```
src/environments/
```

### 12. AngularFire

Edit package.json

```json
"dependencies": {
  "angularfire2": "5.0.0-rc.11",
  "core-js": "2.5.7",
  "firebase": "5.3.0",
},
```

Edit src/environments/environment.ts

```ts
export const environment = {
  production: false,
  firebase: {
    apiKey: "XXXXX",
    authDomain: "XXXX",
    databaseURL: "XXXX",
    projectId: "XXXX",
    storageBucket: "XXXX",
    messagingSenderId: "XXXX"
  }
};
```

Edit src/environments/environment.prod.ts

```ts
export const environment = {
  production: true,
  firebase: {
    apiKey: "XXXXX",
    authDomain: "XXXX",
    databaseURL: "XXXX",
    projectId: "XXXX",
    storageBucket: "XXXX",
    messagingSenderId: "XXXX"
  }
};
```

Edit src/app/app.module.ts

```
import { AngularFireModule } from 'angularfire2';
import { AngularFireAuthModule } from 'angularfire2/auth';
import { AngularFirestoreModule } from 'angularfire2/firestore';

    IonicModule.forRoot(),
    AngularFireModule.initializeApp(environment.firebase),
    AngularFirestoreModule.enablePersistence(),
    AngularFireAuthModule,
    AngularFirestoreModule,  
```

### 12. Fix: Tree type is not supported when running, ng generate @ngrx/schematics:feature task --group

Remove from package.json

```
@ionic/ng-toolkit
@ionic/schematics-angular
@angular-devkit/architect
@angular-devkit/build-angular
@angular-devkit/core
@angular-devkit/schematics
```

Remove from angular.json

```
"cli": {
  "defaultCollection": "@ionic/schematics-angular"
},
"schematics": {
  "@ionic/schematics-angular:component": {
    "styleext": "scss"
  },
  "@ionic/schematics-angular:page": {
    "styleext": "scss"
  }
}
```
