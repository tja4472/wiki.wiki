- [Update Ubuntu via the Command Line](#update-ubuntu-via-the-command-line)
- [Delete folder](#delete-folder)
- [Run ‘sudo’ Command Without Entering a Password](#run-sudo-command-without-entering-a-password)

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
