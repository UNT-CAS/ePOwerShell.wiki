The request method allows you to specify any request and parameters to the API.  All other functions use this method.

This method returns a `PSCustomObject`.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Core.Help

```powershell
$ePO.Request('core.help')
```

## System.Find

```powershell
$ePO.Request('system.find', @{'searchText'=$env:ComputerName})
```
