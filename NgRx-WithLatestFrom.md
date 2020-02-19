## From [RFC: Change behavior of ofType in Effects to be more consistent when combining observables](https://github.com/ngrx/platform/issues/2222)

There are two predominant things you do when listening to an action after using the ofType operator:

```ts
actions.pipe(
  ofType('SOME_ACTION')
  someMap(action => doSomething(action))
)
```

and

```ts
actions.pipe(
  ofType('SOME_ACTION'),
  withLatestFrom(store.select(someThing)),
  someMap(([action, latest]) => doSomething(action, latest))
);
```

These have two different behaviors as far as effects are concerned. The first one doesn't do anything until the action is dispatched, which is what it should do.

The second one immediately subscribes to the withLatestFrom whether the action is dispatched yet or not. If that state used by the selector is not initialized yet, you could get an error you're not expecting. In order to make it "lazy" you end up having to nest it within a flattening observable operator.

```ts
actions.pipe(
  ofType('SOME_ACTION'),
  someMap(action =>
    of(action).pipe(
      withLatestFrom(store.select(someThing)),
      someMap(([action, latest]) => doSomething(action, latest))
    )
)
```

We document this here: https://ngrx.io/guide/effects#incorporating-state
