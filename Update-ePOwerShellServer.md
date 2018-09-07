## Alias

`Update-ePOServer`

## Available Parameters

* Server
* Port
* Credentials

## Process

* Requires `Set-ePOwerShellServer` to be run first
* Updates `$Script:ePOwerShell` value with new values

## Examples

### Example 1 - Updates server path

```powershell
PS> Get-ePOwerShellServer

Name                            Value
----                            -----
Port                            1234
Server                          https://My-ePO-Server.domain.com
Credentials                     System.Management.Automation.PSCredential

PS> Update-ePOwerShellServer -Server 'https://My-ePO-Server-2.domain.com'
PS> Get-ePOwerShellServer

Name                            Value
----                            -----
Port                            1234
Server                          https://My-ePO-Server-2.domain.com
Credentials                     System.Management.Automation.PSCredential
```

### Example 2 - Update port number

```powershell
PS> Get-ePOwerShellServer

Name                            Value
----                            -----
Port                            1234
Server                          https://My-ePO-Server.domain.com
Credentials                     System.Management.Automation.PSCredential

PS> Update-ePOwerShellServer -Port 4321
PS> Get-ePOwerShellServer

Name                            Value
----                            -----
Port                            4321
Server                          https://My-ePO-Server-2.domain.com
Credentials                     System.Management.Automation.PSCredential
```