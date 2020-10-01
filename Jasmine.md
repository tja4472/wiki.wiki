```ts
let spyObjRouterStateSnapshot: jasmine.SpyObj<RouterStateSnapshot>;

// create a jasmine spy object, of the required type
// toString is because we have to mock at least one method
spyObjRouterStateSnapshot = jasmine.createSpyObj<RouterStateSnapshot>(
  'RouterStateSnapshot',
  ['toString']
);
```

- https://jasmine.github.io/api/3.6/jasmine.html#.createSpyObj
