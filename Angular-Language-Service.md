https://github.com/angular/vscode-ng-language-service

### 0.1.9

- Doesn't like unnecessary commas in tsconfig.json.
- Form Group angular identifier '' is not defined. '\_\_type' https://github.com/angular/vscode-ng-language-service/issues/126  
Instead of
`username.errors.required`
use
`username.hasError('required')`
