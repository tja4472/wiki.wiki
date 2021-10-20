- [Websites](#websites)
- [Rules](#rules)
  - [consistent-type-assertions](#consistent-type-assertions)
    - [assertionStyle: as](#assertionstyle-as)
    - [assertionStyle: never](#assertionstyle-never)

# Websites

- https://github.com/angular-eslint/angular-eslint

# Rules

## consistent-type-assertions

https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/consistent-type-assertions.md

### assertionStyle: as

```json
// .eslintrc.json
{
  "overrides": [
    {
      "rules": {
        "@typescript-eslint/consistent-type-assertions": [
          "error",
          { "assertionStyle": "as", "objectLiteralTypeAssertions": "never" }
        ]
      }
    }
  ]
}
```

### assertionStyle: never

```json
// .eslintrc.json
{
  "overrides": [
    {
      "rules": {
        "@typescript-eslint/consistent-type-assertions": [
          "error",
          { "assertionStyle": "never" }
        ]
      }
    }
  ]
}
```
