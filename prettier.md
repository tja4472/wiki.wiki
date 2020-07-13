## Install

`npm install --save-dev --save-exact prettier`

`npm install --save-dev --save-exact tslint-config-prettier`

### prettier.config.js

```js
module.exports = {
  printWidth: 80,
  tabWidth: 2,
  useTabs: false,
  semi: true,
  singleQuote: true,
  trailingComma: 'es5',
  bracketSpacing: true,
  jsxBracketSameLine: false,
  arrowParens: 'always',
  rangeStart: 0,
  rangeEnd: Infinity,
  requirePragma: false,
  insertPragma: false,
  proseWrap: 'preserve',
  endOfLine: 'auto',
};
```

### .prettierignore

```
package.json
package-lock.json
dist
```

### Add scripts to package.json

```json
"prettier:write": "prettier --write \"**/*.{js,json,css,scss,less,md,ts,html,component.html}\"",
```

old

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
