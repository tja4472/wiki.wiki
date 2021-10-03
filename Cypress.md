- [Websites](#websites)
- [Install Cypress](#install-cypress)
- [Update package.json](#update-packagejson)
- [Add tsconfig.json](#add-tsconfigjson)
- [Add typescipt.spec.ts](#add-typesciptspects)
- [Add Angular test files](#add-angular-test-files)
  - [Add po.ts](#add-pots)
  - [Add angular.spec.ts](#add-angularspects)

# Websites

- https://www.cypress.io/
- [GitHub](https://github.com/cypress-io/cypress)

# Install Cypress

```bash
npm install --save-dev --save-exact cypress
```

```bash
npx cypress open
```

# Update package.json

```json
{
  "scripts": {
    "cypress:open": "cypress open",
    "cypress:run": "cypress run"
  }
}
```

# Add tsconfig.json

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

# Add typescipt.spec.ts

In `cypress/integration` folder.

```ts
it('works', () => {
  cy.wrap('foo').should('equal', 'foo');
});
```

# Add Angular test files

## Add po.ts

In `cypress\support` folder.

```ts
// we could place this url into cypress.json as "baseUrl"
const url = 'http://localhost:4200';

export const navigateTo = () => cy.visit(url);

export const getGreeting = () => cy.get('.toolbar > span');
```

## Add angular.spec.ts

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
