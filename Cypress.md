- [1. Links](#1-links)
- [2. Install Cypress](#2-install-cypress)
- [3. Update package.json](#3-update-packagejson)
- [4. Add tsconfig.json](#4-add-tsconfigjson)
- [5. Add typescipt.spec.ts](#5-add-typesciptspects)
- [6. Add Angular test files](#6-add-angular-test-files)
  - [6.1. Add po.ts](#61-add-pots)
  - [6.2. Add angular.spec.ts](#62-add-angularspects)
- [7. Hooks](#7-hooks)
- [8. Excluding and Including Tests](#8-excluding-and-including-tests)
- [spy.getCall](#spygetcall)

# 1. Links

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

# 7. Hooks

https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests#Hooks

```ts
before(() => {
  // root-level hook
  // runs once before all tests
});

beforeEach(() => {
  // root-level hook
  // runs before every test block
});

afterEach(() => {
  // runs after each test block
});

after(() => {
  // runs once all tests are done
});

describe('Hooks', () => {
  before(() => {
    // runs once before all tests in the block
  });

  beforeEach(() => {
    // runs before each test in the block
  });

  afterEach(() => {
    // runs after each test in the block
  });

  after(() => {
    // runs once after all tests in the block
  });
});
```

# 8. Excluding and Including Tests

https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests#Excluding-and-Including-Tests

To run a specified suite or test, append .only to the function.

```ts
it.only('returns "fizz" when number is multiple of 3', () => {
  numsExpectedToEq([9, 12, 18], 'fizz');
});
```

To skip a specified suite or test, append .skip() to the function. All nested suites will also be skipped.

```ts
it.skip('returns "fizz" when number is multiple of 3', () => {
  numsExpectedToEq([9, 12, 18], 'fizz');
});
```

# spy.getCall

```typescript
it('Sinon spy', () => {
  // https://sinonjs.org/releases/v15/spies/
  // https://docs.cypress.io/api/commands/spy

  const obj = {
    foo(s: string) {},
  };

  const spy = cy.spy(obj, 'foo').as('anyArgs');

  obj.foo('hello');

  cy.get('@anyArgs').should('be.called');

  cy.get('@anyArgs').should((a) => {
    // eslint-disable-next-line @typescript-eslint/consistent-type-assertions
    const spy = a as unknown as Sinon.SinonSpy;
    expect(spy.callCount).to.be.equal(1);

    expect(spy.args[0][0]).to.be.equal('hello');

    const spyCall = spy.getCall(0);
    expect(spyCall.args[0]).to.be.equal('hello');
  });
});
```
