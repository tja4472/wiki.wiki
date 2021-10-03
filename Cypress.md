- [Websites](#websites)
- [Install Cypress](#install-cypress)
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

package.json

```json
  "scripts": {
    "cy:run": "cypress run",
    "cy:open": "cypress open"
  },
```

Add tsconfig.json to cypress folder

```json
{
  "compilerOptions": {
    "strict": true,
    "baseUrl": "../node_modules",
    "target": "es5",
    "lib": ["es5", "dom"],
    "types": ["cypress"]
  },
  "include": ["**/*.ts"]
}
```

Add spec.ts to cypress/integration folder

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
