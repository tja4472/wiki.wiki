## Install

`npm install --save-dev --save-exact prettier`

`npm install --save-dev --save-exact tslint-config-prettier`

### Create .prettierrc file

```json
{
  "singleQuote": true,
  "trailingComma": "es5",
  "requirePragma": false,
  "arrowParens": "always"
}
```

### Add scripts to package.json

```json
"prettier:list": "prettier --list-different \"./{e2e,src}/**/*.{scss,ts}\" || ECHO .",
"prettier:write": "prettier --write \"./{e2e,src}/**/*.{scss,ts}\"",
"tslint-check": "tslint-config-prettier-check ./tslint.json"
```

### Update tslint.json

```json
{
  "extends": ["tslint:latest", "tslint-config-prettier"]
}
```
