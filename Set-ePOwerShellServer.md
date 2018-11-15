## Alias

`Set-ePOServer`

## Available Parameters

* Server
* Port
* Credentials

## Process

1. You can set these parameters by storing a json at $env:ePOwerShell
    * See the [Local Settings](./Local-Settings) page for more details
2. Sets the parameters for all ePOwerShell functions to utilize

## Examples

### Example 1 - Set the required ePO settings using $env:ePOwerShell

```powershell
PS> $env:ePOwerShell
C:\Users\Someone\ePOwerShell.json

PS> Test-Path $env:ePOwerShell
True

PS> Set-ePOwerShellServer
```

*Note: JSON file configuration described in [Local Settings](Local-Settings)*

### Example 2 - Set the required ePO settings by passing in the parameters manually

```powershell
PS> $ePOSettings = @{
    Server = 'https://your-epo-server.com'
    Port = 1234
    Credentials = (Get-Credential)
}

PS> Set-ePOwerShellServer @ePOSettings
```