- [eslint.options](#eslintoptions)
- [typescript.preferences.useAliasesForRenames](#typescriptpreferencesusealiasesforrenames)
  - [useAliasesForRenames = true](#usealiasesforrenames--true)
  - [useAliasesForRenames = false](#usealiasesforrenames--false)
- [search.exclude](#searchexclude)

# eslint.options

```json
"eslint.options": {
  "parserOptions": { "ecmaVersion": 2017 },
  "env": { "es6": true }
}
```

# typescript.preferences.useAliasesForRenames

```ts
// auth\actions\index.ts
import * as SignInPageActions from '@app/auth/actions/sign-in-page.actions';

export { SignInPageActions };
```

Rename symbol `SignInPageActions` to `SignInPageActionsA`.

## useAliasesForRenames = true

```ts
// auth\actions\index.ts
import * as SignInPageActionsA from '@app/auth/actions/sign-in-page.actions';

export { SignInPageActionsA as SignInPageActions };
```

## useAliasesForRenames = false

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
