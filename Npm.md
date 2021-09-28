# Version 7

## --legacy-peer-deps

https://docs.npmjs.com/cli/v7/using-npm/config#legacy-peer-deps

```bash
npm install --legacy-peer-deps
```

# Version 6

- [Announcements](https://npm.community/c/announcements?order=activity)
- [Bugs](https://npm.community/c/bugs?order=activity)
- [GitHub](https://github.com/npm/cli)
- [Support](https://npm.community/c/support?order=activity)
- [Documentation](https://docs.npmjs.com/)

## ‘npm outdated’ throw an error (Cannot read property ‘length’ of undefined)

https://npm.community/t/npm-outdated-throw-an-error-cannot-read-property-length-of-undefined/5929

```sh
npm i -g npm@6.9.1-next.0
```

Deleting these files from the command-line should be MUCH quicker:

- PowerShell:

```ps
rm node_modules -force -recurse
```

- Cmd:

```sh
del /s /f node_modules
```

## cache

- https://docs.npmjs.com/cli/cache.html

### clean

```
npm cache clean --force
```

### verify

```
npm cache verify
```

## npm ci

Install a project with a clean slate.

- https://docs.npmjs.com/cli/ci.html

```
npm ci
```

## AA

```bash
npm ls -g --depth=0
```

```bash
npm uninstall -g @angular/cli
```

```bash
npm outdated -g
```

```bash
npm outdated
```

```bash
npm install npm@latest -g
```

To list all globally linked modules

```sh
npm ls -g --depth=0 --link=true
```
