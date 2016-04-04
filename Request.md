The request method allows you to specify any request and parameters to the API.  All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322). Here's the [ePolicy Orchestrator 5.1 Web API Scripting Guide](https://kc.mcafee.com/corporate/index?page=content&id=PD24810).

# Returns

`[PSCustomObject]` with the results of the query.

Will throw an `[ePO.API]` error if there are issues with the query.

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

Alternatively, use [SystemFind](SystemFind).

## System.Find Exact ComputerName

```powershell
$ePO.Request('system.find', @{'searchText'=$env:ComputerName}) | 
    ?{ $_.'EPOComputerProperties.ComputerName' -eq $env:ComputerName }
```

Alternatively, use [SystemFindComputerName](SystemFindComputerName).