# Visual Studio Code is unable to watch for file changes in this large workspace

https://code.visualstudio.com/docs/setup/linux#_visual-studio-code-is-unable-to-watch-for-file-changes-in-this-large-workspace-error-enospc

```
cat /proc/sys/fs/inotify/max_user_watches
```

The limit can be increased to its maximum by editing /etc/sysctl.conf (except on Arch Linux, read below) and adding this line to the end of the file:

```
fs.inotify.max_user_watches=524288
```

- 65536: initial value
- 262144 = 65536 \* 4
- 524288 = 65536 \* 8

The new value can then be loaded in by running sudo sysctl -p.
