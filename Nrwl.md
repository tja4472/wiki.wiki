. https://nx.dev/

# Create Angular workspace and app

```sh
npx create-nx-workspace@latest myWorkspace --preset=angular --appName="myApp" --style="css" --nx-cloud false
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

```sh
npm run nx -- generate @nrwl/angular:library --name=myLibrary --style=css
```

## Test

```sh
npm run nx -- test my-library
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

```sh
npm run nx -- generate @schematics/angular:service --name=myService --project=my-library
```

- Edit libs/my-library/src/index.ts. Add export from service.

```ts
export * from './lib/my-service.service';
```

To use

```ts
import { MyServiceService } from '@my-workspace/my-library';
```
