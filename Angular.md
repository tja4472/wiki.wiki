- [Links](#links)
- [Tree-shakable providers](#tree-shakable-providers)
- [Add feature module](#add-feature-module)
  - [Generate module](#generate-module)
  - [Generate component](#generate-component)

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

# Tree-shakable providers

- [Providers](https://angular.io/guide/providers)
- [Tree-shakable providers](https://angular.io/guide/dependency-injection#tree-shakable-providers)
- [Tree Shakeable Providers and Services in Angular](https://coryrylan.com/blog/tree-shakeable-providers-and-services-in-angular)

# Add feature module

## Generate module

```bash
npx ng generate @schematics/angular:module --name=ComponentA
```

Result:

```bash
CREATE src/app/component-a/component-a.module.ts
```

## Generate component

```bash
npx ng generate @schematics/angular:component --name=component-a/ComponentA
```

Result:

```bash
CREATE src/app/component-a/component-a/component-a.component.css (0 bytes)
CREATE src/app/component-a/component-a/component-a.component.html (26 bytes)
CREATE src/app/component-a/component-a/component-a.component.spec.ts (655 bytes)
CREATE src/app/component-a/component-a/component-a.component.ts (294 bytes)
UPDATE src/app/component-a/component-a.module.ts (288 bytes)
```
