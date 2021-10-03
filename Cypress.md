- [Websites](#websites)
- [Install Cypress](#install-cypress)
- [Update package.json](#update-packagejson)
- [Add tsconfig.json](#add-tsconfigjson)
- [Add typescipt.spec.ts](#add-typesciptspects)
- [Add Angular test files](#add-angular-test-files)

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

In `cypress/integration` folder

```ts
it('works', () => {
  cy.wrap('foo').should('equal', 'foo');
});
```

# Add Angular test files

cypress\support\po.ts

```ts
// we could place this url into cypress.json as "baseUrl"
const url = 'http://localhost:4200';

export const navigateTo = () => cy.visit(url);

export const getGreeting = () => cy.get('app-root h1');
// export const getGreeting = () => cy.get('[data-test=title]');
```

cypress\integrations\angular-spec.ts

```ts
import { navigateTo, getGreeting } from '../support/po';

describe('Hello Angular', () => {
  beforeEach(navigateTo);

  it('should display welcome message', () => {
    getGreeting().contains('Welcome to');
  });

  it('has 3 links', () => {
    cy.get('app-root li a').should('have.length', 3);
  });
});
```
