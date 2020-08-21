# Environment Variables

- https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7

## Display Environment Variable

```sh
get-childitem Env:computername

# Name                           Value
# ----                           -----
# COMPUTERNAME                   LAPTOP-B0ELNLEU
```

# Run batch file

```sh
PS C:\VSCode\2020\temp> .\test.bat

# 'C:\VSCode\2020\temp>echo 'ddddd'
# 'ddddd'
```

# Delete a Single File or Folder

```sh
Remove-Item –path c:\testfolder –recurse
```

May need -force
