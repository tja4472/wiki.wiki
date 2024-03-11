- [How to Fix JavaScript Heap Out of Memory Error on macOS and Linux](#how-to-fix-javascript-heap-out-of-memory-error-on-macos-and-linux)
- [Update Ubuntu via the Command Line](#update-ubuntu-via-the-command-line)
- [Check Ubuntu Version](#check-ubuntu-version)
- [Take screenshot](#take-screenshot)
- [Pending Update of Snap Store](#pending-update-of-snap-store)
- [snap has no updates available](#snap-has-no-updates-available)
- [Change Boot Order in Windows Linux Dual Boot with Grub Customizer](#change-boot-order-in-windows-linux-dual-boot-with-grub-customizer)
- [Environment variable](#environment-variable)
  - [Set](#set)
  - [Print](#print)
  - [System-wide Environment Variables](#system-wide-environment-variables)
- [Install Chrome](#install-chrome)
- [Manuals](#manuals)
  - [apt-key](#apt-key)
  - [sh](#sh)
  - [wget](#wget)
- [Delete folder](#delete-folder)
- [Run ‘sudo’ Command Without Entering a Password](#run-sudo-command-without-entering-a-password)
- [NVM - Node Version Manager](#nvm---node-version-manager)
  - [Website](#website)
  - [Find version of nvm](#find-version-of-nvm)
  - [Install or update nvm](#install-or-update-nvm)
  - [Get the latest LTS version of node and migrate your existing installed packages](#get-the-latest-lts-version-of-node-and-migrate-your-existing-installed-packages)
  - [List versions](#list-versions)
  - [Set default node version](#set-default-node-version)
  - [Migrating Global Packages While Installing](#migrating-global-packages-while-installing)
  - [Get the latest supported npm version on the current node version:](#get-the-latest-supported-npm-version-on-the-current-node-version)
- [Setup development environment](#setup-development-environment)
  - [Install vscode](#install-vscode)
  - [Setup Google Account](#setup-google-account)
  - [Install Chrome](#install-chrome-1)
  - [Install git](#install-git)
  - [Install vscode extension](#install-vscode-extension)
  - [Install nvm](#install-nvm)
  - [Install Java](#install-java)

# How to Fix JavaScript Heap Out of Memory Error on macOS and Linux

```bash
export NODE_OPTIONS=--max-old-space-size=4096
```

# Update Ubuntu via the Command Line

```bash
sudo apt update && sudo apt upgrade -y
```

# Check Ubuntu Version

```bash
lsb_release -a
```

# Take screenshot

- https://ubuntuhandbook.org/index.php/2020/09/7-screenshot-tools-ubuntu-desktop/

- whole screen: Press PrintScreen.
- focused app: Press Alt + PrintScreen.
- selected area: Press Shift + PrintScreen.

Result saved in Pictures.

- Launch the tool by searching for `screenshot` from system application folder.

# Pending Update of Snap Store

```bash
sudo snap refresh
```

# snap has no updates available

```bash
killall snap-store
```

# Change Boot Order in Windows Linux Dual Boot with Grub Customizer

https://itsfoss.com/install-grub-customizer-ubuntu/

https://launchpad.net/grub-customizer

https://launchpad.net/~danielrichter2007/+archive/ubuntu/grub-customizer

```bash
sudo add-apt-repository ppa:danielrichter2007/grub-customizer
sudo apt-get update
sudo apt-get install grub-customizer
```

# Environment variable

## Set

```bash
export TS_JEST_LOG=ts-jest.log
```

## Print

```bash
printenv TS_JEST_LOG
```

## System-wide Environment Variables

For system-wide environment variables, edit the /etc/environment file. This file contains a list of key-value pairs, one per line:

```bash
sudo nano /etc/environment
```

Add your environment variable at the end of the file:

```bash
MY_VARIABLE="My Value"
```

Save and exit the file. For the changes to take effect, either reboot the system or run:

```bash
source /etc/environment
```

# Install Chrome

https://www.ubuntuupdates.org/ppa/google_chrome

1. Add Key:

   ```bash
   wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
   ```

1. Set repository:
   ```bash
   sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
   ```
1. Install package:
   ```bash
   sudo apt-get update
   ```
   ```bash
   sudo apt-get install google-chrome-stable
   ```

# Manuals

## apt-key

apt-key - APT key management utility

apt-key [--keyring filename] {add filename | del keyid | export keyid | exportall | list | finger | adv | update | net-update | {-v | --version} | {-h | --help}}

https://manpages.ubuntu.com/manpages/focal/man8/apt-key.8.html

- `add` _filename_

  Add a new key to the list of trusted keys. The key is read from the filename given with the parameter filename or if the filename is `-` from standard input.

```bash
sudo apt-key add -
```

- `list`

  List trusted keys with fingerprints.

## sh

sh — shell, the standard command language interpreter

sh −c [−abCefhimnuvx] [−o option]... [+abCefhimnuvx] [+o option]...
command_string [command_name [argument...]]

https://manpages.ubuntu.com/manpages/focal/en/man1/sh.1posix.html

- `-c`

  Read commands from the command_string operand.

  ```bash
  sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list'
  ```

## wget

Wget - The non-interactive network downloader.

wget [option]... [URL]...

https://manpages.ubuntu.com/manpages/focal/en/man1/wget.1.html

- `-q`

  Turn off Wget's output.

- `-O` _file_

  If `-` is used as file, documents will be printed to standard output, disabling link conversion.

```bash
wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub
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

## Find version of nvm

```bash
nvm --version
```

## Install or update nvm

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```

## Get the latest LTS version of node and migrate your existing installed packages

```bash
nvm install 'lts/*' --reinstall-packages-from=current
```

## List versions

```bash
nvm ls
```

## Set default node version

To set a default Node version to be used in any new shell, use the alias 'default':

```bash
nvm alias default node
```

```bash
nvm alias default 14.18.1
```

## Migrating Global Packages While Installing

If you want to install a new version of Node.js and migrate npm packages from a previous version:

```bash
nvm install node --reinstall-packages-from=node
```

This will first use "nvm version node" to identify the current version you're migrating packages from. Then it resolves the new version to install from the remote server and installs it. Lastly, it runs "nvm reinstall-packages" to reinstall the npm packages from your prior version of Node to the new one.
i.e. v16.10.0 --> v17.0.1

To update npm at the same time add the --latest-npm flag, like this:

```bash
nvm install 'lts/*' --reinstall-packages-from=default --latest-npm
```

## Get the latest supported npm version on the current node version:

```bash
nvm install-latest-npm
```

# Setup development environment

## Install vscode

- From Ubuntu Software.

## Setup Google Account

- Settings

## Install Chrome

- Download file and save https://www.google.com/chrome/
- Right click on file `open with software install`.

## Install git

- https://git-scm.com/download/linux

```bash
sudo add-apt-repository ppa:git-core/ppa
```

```bash
sudo apt update
```

```bash
sudo apt install git
```

```bash
git config --global core.autocrlf input
```

```bash
git config --global user.name "Tim"
```

```bash
git config --global user.email tja2353@gmail.com
```

```bash
git config --global pull.rebase false
```

## Install vscode extension

To allow logging in to GitHub.

GitHub Pull Requests and Issues
v0.32.0

## Install nvm

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

```bash
nvm install 'lts/*'
```

```bash
nvm install-latest-npm
```

## Install Java

Required to run Firebase emulators

https://openjdk.java.net/install/

```bash
sudo apt-get install openjdk-8-jre
```
