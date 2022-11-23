https://yarnpkg.com/

# Node.js <16.10

See https://yarnpkg.com/getting-started/install#updating-to-the-latest-versions

# corepack

Corepack is included by default with all Node.js installs, but is currently opt-in. To enable it, run the following command:

```bash
corepack enable
```

# Updating the global Yarn version

```bash
corepack prepare yarn@stable --activate
```

# Installing all the dependencies

```bash
yarn
yarn install
```
