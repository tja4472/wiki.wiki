- [GitHub](https://github.com/ngrx/platform)
- [Issues](https://github.com/ngrx/platform/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)

- [NgRx: Patterns and Techniques](https://blog.nrwl.io/ngrx-patterns-and-techniques-f46126e2b1e5)

# Install

```bash
npm install @ngrx/schematics --save-dev --save-exact
npm install @ngrx/store --save-exact
npm install @ngrx/effects --save-exact
npm install @ngrx/entity --save-exact
npm install @ngrx/store-devtools --save-exact
npm install @ngrx/router-store --save-exact
npx ng config cli.defaultCollection @ngrx/schematics
```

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
  concatMap(a =>
    this.service.fetch(a.bar).pipe(
      map(resp => new FooSuccess(resp)),
      catchError(e => of(new FooError()))
    )
  )
);
```
