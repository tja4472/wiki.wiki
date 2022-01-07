# typescript.preferences.renameShorthandProperties

```ts
// auth\actions\index.ts
import * as SignInPageActions from '@app/auth/actions/sign-in-page.actions';

export { SignInPageActions };
```

Rename symbol `SignInPageActions` to `SignInPageActionsA`.

## renameShorthandProperties = true

```ts
// auth\actions\index.ts
import * as SignInPageActionsA from '@app/auth/actions/sign-in-page.actions';

export { SignInPageActionsA as SignInPageActions };
```

## renameShorthandProperties = false

```ts
// auth\actions\index.ts
import * as SignInPageActionsA from '@app/auth/actions/sign-in-page.actions';

export { SignInPageActions };

// consumer.ts
import { SignInPageActionsA } from '@app/auth/actions';
```

# search.exclude

```json
{
  "search.exclude": {
    "package-lock.json": true
  }
}
```
