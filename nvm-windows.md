https://github.com/coreybutler/nvm-windows

## Update npm

- [Batch File - updateNpm.bat](Batch-Files)

```sh
# powershell
# C:\VSCode\2020\git-hub-tim\wiki.wiki\batch-files
.\updateNpm latest
```

```sh
npm i -g npm@6.9.1-next.0
```

```sh
npm ERR! path C:\Program Files\nodejs\npm.cmd
npm ERR! code EEXIST
npm ERR! Refusing to delete C:\Program Files\nodejs\npm.cmd: is outside C:\Program Files\nodejs\node_modules\npm and not a link
npm ERR! File exists: C:\Program Files\nodejs\npm.cmd
npm ERR! Move it away, and try again.
```

```sh
cd C:\Users\Tim\AppData\Roaming\nvm\v10.16.0
mv npm npm-old
mv npm.cmd npm-old.cmd
cd node_modules\
mv npm npm-old
cd npm-old\bin
node npm-cli.js i -g npm@6.9.1-next.0
# Tidy up
cd C:\Users\Tim\AppData\Roaming\nvm\v10.16.0
rm npm-old
rm npm-old.cmd
cd node_modules\
rm -r npm-old
```

## Install Yarn

Install globally.

https://yarnpkg.com/en/docs/install#windows-stable

Not recommended, https://yarnpkg.com/en/docs/install#alternatives-stable

```sh
npm install -g yarn
```
