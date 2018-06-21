# Schematics

https://github.com/angular/angular-cli/blob/master/packages/angular/cli/README.md#generating-and-serving-an-angular-project-via-a-development-server

https://github.com/angular/angular-cli/wiki/generate

```powershell
ionic generate --help

ionic generate - (experimental) Automatically create framework components

    Automatically create components for your Ionic app.

    This command uses the Angular CLI to generate components.

      - List generators with the --list option.
      - For a detailed list of options for each generator, use ng generate
    <type> --help.
      - For page types, use ng generate <type> --help --collection
    @ionic/schematics-angular.

    ionic generate is more opinionated than ng generate. Aside from simpler
    generator types (classes, interfaces, modules, enums), generated files are
    placed in src/app/<type>/<name>/. See the CLI documentation[1] for an
    overview of recommended project structure.

    Remember, you can use slashes in name to nest components deeper, but you
    must specify the full path within src/app/. For example, specify a name of
    pages/tabs-page/tab1 to generate page files at
    src/app/pages/tabs-page/tab1/.

    To test a generator before file modifications are made, use the --dry-run
    option.

    [1]: https://ionicframework.com/docs/cli/projects.html#project-structure

  Usage:

    $ ionic generate <type> <name> [options]

  Inputs:

    type ..................... The type of generator (e.g. page, component,
                               service, module; use --list to see all)
    name ..................... The name of the component being generated

  Options:

    --list, -l ............... List available generators
    --dry-run, -d ............ Run generate without making any file changes
    --force, -f .............. Force overwriting of files

  Examples:

    $ ionic generate
    $ ionic generate --list
    $ ionic generate -d
    $ ionic generate page
    $ ionic generate page contact
    $ ionic generate component pages/contact/form
    $ ionic generate component form --change-detection OnPush
    $ ionic generate directive ripple --skip-import
    $ ionic generate s services/api/user
```

```
 ionic generate --list
name      | alias | collection                | properties
-----------------------------------------------------------------------------------------
page      | pg    | @ionic/schematics-angular | --project, --prefix, --styleext, --spec,
          |       |                           | --flat, --selector, --module,
          |       |                           | --route-path
component | c     | @schematics/angular       | --project, --inline-style,
          |       |                           | --inline-template, --view-encapsulation,
          |       |                           | --change-detection, --prefix,
          |       |                           | --styleext, --spec, --flat,
          |       |                           | --skip-import, --selector, --module,
          |       |                           | --export
service   | s     | @schematics/angular       | --project, --flat, --spec
module    | m     | @schematics/angular       | --project, --routing, --routing-scope,
          |       |                           | --spec, --flat, --common-module,          |       |                           | --module
class     | cl    | @schematics/angular       | --project, --spec, --type
directive | d     | @schematics/angular       | --project, --prefix, --spec,
          |       |                           | --skip-import, --selector, --flat,
          |       |                           | --module, --exportguard     | g     | @schematics/angular       | --spec, --flat, --project
pipe      | p     | @schematics/angular       | --project, --flat, --spec,
          |       |                           | --skip-import, --module, --export
interface | i     | @schematics/angular       | --project, --prefix, --type
enum      | e     | @schematics/angular       | --project
```

### ionic generate module path-to/ModuleName

```bash
CREATE src/app/path-to/module-name/module-name.module.spec.ts (308 bytes)
CREATE src/app/path-to/module-name/module-name.module.ts (194 bytes)
```

```typescript
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";

@NgModule({
  imports: [CommonModule],
  declarations: []
})
export class ModuleNameModule {}
```

### ng generate module path-to/ModuleName

```bash
CREATE src/app/path-to/module-name/module-name.module.spec.ts (308 bytes)
CREATE src/app/path-to/module-name/module-name.module.ts (194 bytes)
```

```typescript
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";

@NgModule({
  imports: [CommonModule],
  declarations: []
})
export class ModuleNameModule {}
```

###  npx ng generate module path-to/ModuleName --flat false

```bash
CREATE src/app/path-to/module-name/module-name.module.spec.ts (308 bytes)
CREATE src/app/path-to/module-name/module-name.module.ts (194 bytes)
```

### ng generate module path-to/ModuleName --routing

```bash
CREATE src/app/path-to/module-name/module-name-routing.module.ts (253 bytes)
CREATE src/app/path-to/module-name/module-name.module.spec.ts (308 bytes)
CREATE src/app/path-to/module-name/module-name.module.ts (296 bytes)
```

### ng generate module path-to/ModuleName --flat true

```bash
CREATE src/app/path-to/module-name.module.spec.ts (308 bytes)
CREATE src/app/path-to/module-name.module.ts (194 bytes)
```

### ng generate module User --flat false

```bash
CREATE src/app/user/user.module.spec.ts (259 bytes)
CREATE src/app/user/user.module.ts (188 bytes)
```

### ng generate feature user/User -m user --group

```bash
CREATE src/app/user/actions/user.actions.ts (229 bytes)
CREATE src/app/user/reducers/user.reducer.ts (381 bytes)
CREATE src/app/user/reducers/user.reducer.spec.ts (322 bytes)
CREATE src/app/user/effects/user.effects.ts (328 bytes)
CREATE src/app/user/effects/user.effects.spec.ts (577 bytes)
UPDATE src/app/user/user.module.ts (484 bytes)
```
