- [Links](#links)
- [Create a workspace and initial application](#create-a-workspace-and-initial-application)
- [Tree-shakable providers](#tree-shakable-providers)
- [Create component - ComponentBComponent](#create-component---componentbcomponent)
  - [Generate module](#generate-module)
  - [Generate component](#generate-component)
  - [Create public-api.ts](#create-public-apits)
  - [Create index.ts](#create-indexts)

# Links

- [Angular Home](https://angular.io/)
- [GitHub](https://github.com/angular/angular)
- [Issues](https://github.com/angular/angular/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- [Changelog](https://github.com/angular/angular/blob/master/CHANGELOG.md)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/angular?tab=Active)
- [NgModules](https://angular.io/guide/ngmodules)
- [Routing & Navigation](https://angular.io/guide/router)
- [Testing](https://angular.io/guide/testing)
- https://update.angular.io/

# Create a workspace and initial application

```bash
ng new my-app --style=scss --routing --ssr=false --inline-style --inline-template
```

# Tree-shakable providers

- [Providers](https://angular.io/guide/providers)
- [Tree-shakable providers](https://angular.io/guide/dependency-injection#tree-shakable-providers)
- [Tree Shakeable Providers and Services in Angular](https://coryrylan.com/blog/tree-shakeable-providers-and-services-in-angular)

# Create component - ComponentBComponent

## Generate module

```bash
npx ng generate @schematics/angular:module --name=components/ComponentB
```

Result:

```bash
CREATE src/app/components/component-b/component-b.module.ts
```

## Generate component

```bash
npx ng generate @schematics/angular:component --name=components/component-b/ComponentB --flat
```

Result:

```bash
CREATE src/app/components/component-b/component-b.component.css (0 bytes)
CREATE src/app/components/component-b/component-b.component.html (26 bytes)
CREATE src/app/components/component-b/component-b.component.spec.ts (655 bytes)
CREATE src/app/components/component-b/component-b.component.ts (294 bytes)
UPDATE src/app/components/component-b/component-b.module.ts (286 bytes)
```

## Create public-api.ts

`src/app/components/component-b/public-api.ts`

```ts
export * from './component-b.component';
export * from './component-b.module';
```

## Create index.ts

`src/app/components/component-b/index.ts`

```ts
export * from './public-api';
```
