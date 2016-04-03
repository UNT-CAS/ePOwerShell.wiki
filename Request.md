The request method allows you to specify any request and parameters to the API.  All other API methods use this method.

This method returns a `PSCustomObject`.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Core.Help

```powershell
$ePO.Request('core.help')
```

Alternatively, use [CoreHelp](CoreHelp).

## System.Find

```powershell
$ePO.Request('system.find', @{'searchText'=$env:ComputerName})
```

Alternatively, use [SystemFind](SystemFind) or [SystemFindComputerName](SystemFindComputerName).