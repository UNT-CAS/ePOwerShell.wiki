There are three ways to instantiate this class. All three ways assume that you've already imported `ePOwerShell.ps1`:

```powershell
. .\ePOwerShell.ps1
```

# No Arguments

The *no arguments* method assumes that you have a [settings.json](settings.json) file in your *working directory*.

```powershell
$ePO = [ePO]::new()
```

# One Argument

The *one argument* method allows you to target your [settings.json](settings.json) file.

```powershell
$ePO = [ePO]::new('C:\Temp\my_settings.json')
```

# Three Arguments

The *three arguments* method allows you to specify your server, username, and password.

```powershell
$server = 'https://epo.example.com:8443'
$username = 'jdoe'
$password = '4TMmslJDWfRTKRSi2!%dJQ!1g&s5ss'

$ePO = [ePO]::new($server, $username, $password)
```