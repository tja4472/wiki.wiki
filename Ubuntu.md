- [Update Ubuntu via the Command Line](#update-ubuntu-via-the-command-line)
- [Delete folder](#delete-folder)
- [Run ‘sudo’ Command Without Entering a Password](#run-sudo-command-without-entering-a-password)
- [NVM - Node Version Manager](#nvm---node-version-manager)
  - [Website](#website)
  - [List versions](#list-versions)
  - [Set default node version](#set-default-node-version)
  - [Migrating Global Packages While Installing](#migrating-global-packages-while-installing)

# Update Ubuntu via the Command Line

```bash
sudo apt update && sudo apt upgrade -y
```

# Delete folder

```bash
rm -r /path/to/folderName
```

# Run ‘sudo’ Command Without Entering a Password

This setting is done in the `/etc/sudoers` file.

1. Open sudoers file.

   ```bash
   sudo visudo
   ```

1. Add the following line after `%sudo`.
   ```text
   tim ALL=(ALL) NOPASSWD: ALL
   ```

# NVM - Node Version Manager

## Website

https://github.com/nvm-sh/nvm

## List versions

```bash
nvm ls
```

## Set default node version

To set a default Node version to be used in any new shell, use the alias 'default':

```bash
nvm alias default node
```

## Migrating Global Packages While Installing

If you want to install a new version of Node.js and migrate npm packages from a previous version:

```bash
nvm install node --reinstall-packages-from=node
```
