- [GitHub](https://github.com/ReactiveX/rxjs)
- [Issues](https://github.com/ReactiveX/rxjs/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/rxjs?tab=Active)
- [Changelog](https://github.com/ReactiveX/rxjs/blob/master/CHANGELOG.md)
- [Migration](https://github.com/ReactiveX/rxjs/blob/master/docs_app/content/guide/v6/migration.md)

1.  **rxjs:** Creation methods, types, schedulers and utilities

```ts
import { defer, empty, from, Observable, of } from "rxjs";
```

2.  **rxjs/operators:** All pipeable operators:

```ts
import {
  catchError,
  concatMap,
  filter,
  map,
  switchMap,
  take,
  tap
} from "rxjs/operators";
```

```
Observable.fromPromise --> from
```

#### Inner map replaces resultSelector

```ts
this.afAuth.authState
  .pipe(
    filter(firebaseUser => !!firebaseUser),
    switchMap(firebaseUser =>
      this.userDataService.getItem$(firebaseUser.uid).pipe(
        take(1),
        // inner map
        map(userData => ({ firebaseUser, userData }))
      )
    )
  )
  .subscribe(x => {
    console.log("Signed In>", x.firebaseUser.uid, x.userData);
    const user: UserModel = {
      email: x.firebaseUser.email,
      name: x.firebaseUser.displayName
    };

    this.authStateReplaySubject.next(user);
  });
```
- https://blog.rangle.io/rxjs-where-is-the-if-else-operator/
- https://blog.angular-university.io/rxjs-higher-order-mapping/
