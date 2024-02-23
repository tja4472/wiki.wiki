- [Object Literal Initialization](#object-literal-initialization)
- [Dynamic Initialization Using Interfaces](#dynamic-initialization-using-interfaces)
- [Dynamic Initialization Using Types](#dynamic-initialization-using-types)
- [Using arrow function](#using-arrow-function)
- [Using named function](#using-named-function)
- [Using Factory Functions](#using-factory-functions)
- [Type Assertions](#type-assertions)
- [unary plus (+) operator](#unary-plus--operator)

# Object Literal Initialization

```ts
// Object Literal Initialization
const obj = {
  numberProp: 42,
  stringProp: 'Hello',
};
```

# Dynamic Initialization Using Interfaces

```ts
// Dynamic Initialization Using Interfaces
interface Sample {
  numberProp: number;
  stringProp: string;
}

const obj: Sample = {
  numberProp: 42,
  stringProp: 'Hello',
};
```

# Dynamic Initialization Using Types

```ts
// Dynamic Initialization Using Types
type Sample = {
  numberProp: number;
  stringProp: string;
};

const obj: Sample = {
  numberProp: 42,
  stringProp: 'Hello',
};
```

# Using arrow function

```ts
// Using arrow function
type Sample = {
  numberProp: number;
  stringProp: string;
};

const createSample = () =>
  <Sample>{
    numberProp: 42,
    stringProp: 'Hello',
  };

const obj = createSample();
```

# Using named function

```ts
// Using named function
type Sample = {
  numberProp: number;
  stringProp: string;
};

function createSample() {
  return <Sample>{
    numberProp: 42,
    stringProp: 'Hello',
  };
}

const obj = createSample();
```

# Using Factory Functions

```ts
// Using Factory Functions
//
// Another method to initialize objects is by using factory functions. These
// functions return an object, allowing for more dynamic and flexible
// initialization.
function createSample(num: number, str: string) {
  return {
    numberProp: num,
    stringProp: str,
  };
}

const obj = createSample(42, 'Hello');
```

https://marketsplash.com/tutorials/typescript/how-to-initialize-an-object-in-typescript/

# Type Assertions

- https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions
- https://timdeschryver.dev/blog/stop-misusing-typescript-type-assertions
- https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/consistent-type-assertions.md

```ts
// inline
const customer = { customerId: newid(), name: 'Sarah' } as Customer;
// or a variant with angle brackets
const customer = <Customer>{ customerId: newid(), name: 'Sarah' };

// even better, via a factory method
function createCustomer(name: string) {
  return { customerId: newid(), names } as Customer;
}
```

The code has two problems concerning the correctness of thes objects when the respective type is changed:

- new properties that are required aren't caught.
- existing properties that are removed aren't flagged.

The simple fix is to ditch the type assertions and to replace them with type annotations and return types.

```ts
// inline
const customer: Customer = { customerId: newid(), name: 'Sarah' };

// even better, via a factory method
function createCustomer(name: string): Customer {
  return { customerId: newid(), names };
}
```

e.g.

```ts
export interface Customer {
  customerId: string;
  // comment this to see the impact
  name: string;
  // uncomment this to see the impact
  // newProp: number;
}

const customerNotOk1 = {
  customerId: 'customerId',
  name: 'name',
  somethingElse: '',
} as Customer;
const customerNotOk2 = <Customer>{
  customerId: 'customerId',
  name: 'name',
  somethingElse: '',
};
const customerNotOk4 = { customerId: 'customerId', name: 'name' } as Customer;
const customerNotOk5 = <Customer>{ customerId: 'customerId', name: 'name' };
const customerNotOk6 = { somethingElse: '' } as unknown as Customer;
```

# unary plus (+) operator

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Unary_plus

The unary plus (+) operator precedes its operand and evaluates to its operand but attempts to convert it into a number, if it isn't already.

```ts
console.log(+'12.34');
// expected output: 12.34
```
