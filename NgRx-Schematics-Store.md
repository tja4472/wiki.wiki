# Store

---

## Overview

Generates the initial setup for state management and registering new feature states. It registers the `@ngrx/store-devtools` integration and generates a state management file containing the state interface, the object map of action reducers and any associated meta-reducers.

## Command

```sh
ng generate @ngrx/schematics:store <name> [options]
```

##### OR

```sh
ng generate store <name> [options]
```

##### OR

```sh
ng generate st <name> [options]
```

## Arguments

| Argument  | Description           |
| :-------- | :-------------------- |
| _\<name>_ | The name of the state |

## Options

| Option               | Description                                                |
| :------------------- | ---------------------------------------------------------- |
| --project=_project_  | The name of the project.<br/><br/>Alias: `-p`<br/>Default: |
| --module             | Blah<br/><br/>Alias: `-m`<br/>Default:                     |
| --root=true \| false | Blah<br/><br/>Alias:<br/>Default: `false`                  |
| --statePath          | Blah<br/><br/>Alias:<br/>Default: `reducers`               |
| --stateInterface     | Blah<br/><br/>Alias:<br/>Default: `State`                  |

- `--project`
  - Alias: `-p`
  - Provide the project name where the state files will be created.
- `--module`
  - Alias: `-m`
  - Provide the path to a file containing an `Angular Module` and the feature state will be added to its `imports` array using `StoreModule.forFeature` or `StoreModule.forRoot`.

**--root=true \| false**
  
 When used with the `--module` option, it registers the state within the `Angular Module` using `StoreModule.forRoot`. The `--root` option should only be used to setup the global `@ngrx/store` providers.

- Type: `boolean`
- Default: `false`

- **--root=true \| false**

  When used with the `--module` option, it registers the state within the `Angular Module` using `StoreModule.forRoot`. The `--root` option should only be used to setup the global `@ngrx/store` providers.

  - Type: `boolean`
  - Default: `false`

## Examples

Generate the initial state management files and register it within the `app.module.ts`.

```sh
ng generate store State --root --module app.module.ts

ng generate @ngrx/schematics:store State --root --module app.module.ts
```

```sh
CREATE src/app/reducers/index.ts
UPDATE src/app/app.module.ts
```

| --project | Provide the project name where <pre>the state files</pre> will be created.<br><br>Alias: -p<br>Default: |
| --module | Provide the path to a file containing an `Angular Module` and the feature state will be added to its `imports` array using `StoreModule.forFeature` or `StoreModule.forRoot`. <br><br>Alias: -m<br><br>Default: |

| --flat=true \| false | Flag to indicate if a dir is created. |
| --root=true \| false | Flag to setup the root state or feature state. <br><br>Default: true |
| --module | Allows specification of the declaring module. |
| | (-m) |

|
| --spec | Specifies if a spec file is
generated. |
| --state-interface (-si) | Specifies the interface for the state. |
| --state-path | |

| Option                  |                                    Description |
| :---------------------- | ---------------------------------------------: |
| --flat                  |                                if a dir<br> is |
| created.                |
| --module                |  Allows specification of the declaring module. |
|                         |                                           (-m) |
| --project (-p)          |                       The name of the project. |
| --root                  | Flag to setup the root state or feature state. |
| --spec                  |         Specifies if a spec file is generated. |
| --state-interface (-si) |         Specifies the interface for the state. |
| --state-path            |                                                |

| 0123456789 | 0123456789 Hello                                                                                                                                                                                                                                                                                       |
| :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| --project  | aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa<br/>aaaaa aaaaa aaaaa aaaaa<br/>aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa<br>aaaaa aaaaa aaaaa aaaaa<br>aaaaa aaaaa aaaaa aaaaa<br><br>Alias: -p<br>Default: |
| --project  | aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa<br>aaaaa aaaaa aaaaa aaaaa<br>aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa aaaaa<br>aaaaa aaaaa aaaaa aaaaa<br>aaaaa aaaaa aaaaa aaaaa<br><br>Alias: -p<br>Default:   |
