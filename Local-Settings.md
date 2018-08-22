## Purpose

Rather than manually enter your ePO settings each time you run [`Set-ePOwerShellServer`](./Set-ePOwerShellServer), we've provided 2 methods to store your settings locally.

:bangbang: For security, it is ***STRONGLY*** recommended that you create a service account for this process, and only give it the necessary access to your ePO server.

## Method 1 - Store the ePOwerShell settings json locally

This method requires storing a settings.json locally on your computer, and stores the filepath in your User environment as `$env:ePOwerShell`.

### Example

```powershell
PS> $env:ePOwerShell
C:\Users\Name\ePOwerShell.json

PS> Get-Content $env:ePOwerShell | Out-String
{
    "Server": "Your-ePO-Server.com",
    "Port": 1234,
    "Username": "Domain\\Username",
    "Password": "01000000d08c9ddf0115d1118c7a00c04fc297eb010000004367926e1b21da4ab6320fdc006cb8350000000002000000000003660000c0000000100000001756906a467c838e45003e40caa6de9d0000000004800000a0000000100000006a1baf6fb0b99182ec9ceb796af2a9eb3000000062af8c257c32e3441c1d5f4a2dc0ad050b75d0ef6b284d77b8bde8e752f694b1e550a078b78d752f965ad30542a1e57c14000000c633bbc9d7f684ab63d751b9a4d63e80d4629de9"
}
```

### 1 Liner Setup

```powershell
$Credentials = (Get-Credential); $FilePath = (Read-Host -Prompt "Filepath"); @{Server = (Read-Host -Prompt "Server");Port = (Read-Host -Prompt "Port");Username = $Credentials.Username;Password = ($Credentials.Password | ConvertFrom-SecureString);} | ConvertTo-Json | Out-File $FilePath; [Environment]::SetEnvironmentVariable("ePOwerShell", $FilePath, "User")
```

## Method 2 - Store the ePOwerShell settings in your Environment

This method stores a compressed Json in your User environment as `$env:ePOwerShell`.

### Example

```powershell
PS> $env:ePOwerShell
{"Server":"Your-ePO-Server.com","Port":1234,"Username":"Domain\\Username","Password":"01000000d08c9ddf0115d1118c7a00c04fc297eb010000004367926e1b21da4ab6320fdc006cb8350000000002000000000003660000c0000000100000001756906a467c838e45003e40caa6de9d0000000004800000a0000000100000006a1baf6fb0b99182ec9ceb796af2a9eb3000000062af8c257c32e3441c1d5f4a2dc0ad050b75d0ef6b284d77b8bde8e752f694b1e550a078b78d752f965ad30542a1e57c14000000c633bbc9d7f684ab63d751b9a4d63e80d4629de9"}
```

### 1 liner Setup

```powershell
$Credentials = (Get-Credential); [Environment]::SetEnvironmentVariable("ePOwerShell", (@{Server = (Read-Host -Prompt "Server");Port = (Read-Host -Prompt "Port");Username = $Credentials.Username;Password = ($Credentials.Password | ConvertFrom-SecureString);} | ConvertTo-Json -Compress), "User")
```