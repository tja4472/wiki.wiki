- [GitHub](https://github.com/ngrx/platform)
- [Issues](https://github.com/ngrx/platform/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/ngrx?tab=Active)
- [NgRx: Patterns and Techniques](https://blog.nrwl.io/ngrx-patterns-and-techniques-f46126e2b1e5)
- https://timdeschryver.dev/blog/testing-an-ngrx-project

# Install

```sh
npm install @ngrx/schematics --save-dev --save-exact
npm install @ngrx/store --save-exact
npm install @ngrx/effects --save-exact
npm install @ngrx/entity --save-exact
npm install @ngrx/store-devtools --save-exact
npm install @ngrx/router-store --save-exact
npx ng config cli.defaultCollection @ngrx/schematics
```

# Install Nightly Builds

```sh
npm install github:ngrx/schematics-builds --save-dev

npm install github:ngrx/store-builds
npm install github:ngrx/store-devtools-builds
npm install github:ngrx/effects-builds
npm install github:ngrx/router-store-builds
npm install github:ngrx/entity-builds
```

### Work with Branches - Table test

---

| Git Command                                                              |                                       Description |
| :----------------------------------------------------------------------- | ------------------------------------------------: |
| `git branch`                                                             | List all local branches in the current repository |
| git branch -b <branch-name>                                              |                               Create a new branch |
| git branch -d <branch-name>                                              |                                   Delete a branch |
| git checkout `--no-track -b <branch-name> <remote-name>/<remote-branch>` |    Create a local branch based on a remote branch |

## app.modules.ts

```ts
import { EffectsModule } from '@ngrx/effects';
import { routerReducer, StoreRouterConnectingModule } from '@ngrx/router-store';
import { StoreModule } from '@ngrx/store';
import { StoreDevtoolsModule } from '@ngrx/store-devtools';

@NgModule({
    // ....
    imports: [
        BrowserModule,
        IonicModule.forRoot(),
        AppRoutingModule,
        ComponentsModule,
        // Add these
        StoreModule.forRoot({
          router: routerReducer,
        }),
        EffectsModule.forRoot([]),
        StoreRouterConnectingModule.forRoot({
          stateKey: 'router', // name of reducer key
        }),
        StoreDevtoolsModule.instrument({
          name: 'NgRx 2018',
        }),
        // AuthModule, // <<< ngrx feature module
  ],
```

### Custom RxJS operator for safe calling the service in the Effect

https://github.com/ngrx/platform/issues/1224

```ts
const effect$: Observable<FooSuccess | FooError> = actions$.pipe(
  ofType<Foo>(FOO),
  concatMap((a) =>
    this.service.fetch(a.bar).pipe(
      map((resp) => new FooSuccess(resp)),
      catchError((e) => of(new FooError()))
    )
  )
);
```

### withLatestFrom

```ts
@Effect() someEffect$ = this.actions$
    .ofType(SOME_TYPE)
    .withLatestFrom(someSelector)
    .map(([action: Action, theThingReturnedByYourSelector]) => {
      // Have fun...
    });
```

```ts
import * as authSelector from '../app/auth/auth.selector';

@Effect({ dispatch: false })
save$ = this.actions$.pipe(
  ofType<Save>(TodoListsActionTypes.Save),
  withLatestFrom(this.store.select(authSelector.getUserId)),
  tap(([action, userId]) => {
    this.dataService.save(action.payload, userId);
  }),
);
```

### If using selectors, no need for type

- https://stackoverflow.com/questions/57889620/what-is-the-difference-when-using-feature-state-or-root-state-for-the-store-in-a

```ts
constructor(
  private store: Store<any>,
) {}
```

### Use the right RxJS operator in effects

- If effect can be cancelled, use `switchMap`
  - Use cases: typeaheads, autocomplete
- If effect should always keep the same order, use `concatMap`
  - Use cases: file uploads
- If effect doesn't need to keep the same order, use `mergeMap`
  - Use cases: logging requests
