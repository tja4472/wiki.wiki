- [1. Websites](#1-websites)
- [2. Install Cypress](#2-install-cypress)
- [3. Update package.json](#3-update-packagejson)
- [4. Add tsconfig.json](#4-add-tsconfigjson)
- [5. Add typescipt.spec.ts](#5-add-typesciptspects)
- [6. Add Angular test files](#6-add-angular-test-files)
  - [6.1. Add po.ts](#61-add-pots)
  - [6.2. Add angular.spec.ts](#62-add-angularspects)

# 1. Websites

- https://www.cypress.io/
- [GitHub](https://github.com/cypress-io/cypress)

# 2. Install Cypress

```bash
npm install --save-dev --save-exact cypress
```

```bash
npx cypress open
```

# 3. Update package.json

```json
{
  "scripts": {
    "cypress:open": "cypress open",
    "cypress:run": "cypress run"
  }
}
```

# 4. Add tsconfig.json

In `cypress` folder

```json
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
    "sourceMap": false,
    "strict": true,
    "types": ["cypress"]
  },
  "include": ["**/*.ts"]
}
```

# 5. Add typescipt.spec.ts

In `cypress/integration` folder.

```ts
it('works', () => {
  cy.wrap('foo').should('equal', 'foo');
});
```

# 6. Add Angular test files

## 6.1. Add po.ts

In `cypress\support` folder.

```ts
// we could place this url into cypress.json as "baseUrl"
const url = 'http://localhost:4200';

export const navigateTo = () => cy.visit(url);

export const getGreeting = () => cy.get('.toolbar > span');
```

## 6.2. Add angular.spec.ts

In `cypress\integrations\`

```ts
import { navigateTo, getGreeting } from '../support/po';

describe('Hello Angular', () => {
  beforeEach(navigateTo);

  it('should display welcome message', () => {
    getGreeting().contains('Welcome');
  });
});
```
