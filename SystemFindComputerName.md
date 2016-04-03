This method just simplifies calling of `system.find` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## ComputerName

`[string]`: The exact name of the computer that you're looking for.

# Returns

Only objects where the `EPOComputerProperties.ComputerName` ***exactly matches*** the supplied string. This may be more than one object; depending on your environment.

`[PSCustomObject]` from the [Request](Request) method.

# Example

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

```powershell
$ePO.SystemFindComputerName($env:ComputerName)
```

If `$env:ComputerName` is `Comp001` then this will *only* return ePO computers with that *exact name*.