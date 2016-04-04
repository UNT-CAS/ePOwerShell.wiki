This method just simplifies calling of `detectedsystem.find` via the [Request](Request) method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## SearchText

`[string]`: The string to search for. This may be all or part of a Computer Name.

***Note:*** *If it works the same as [SystemFind](SystemFind), it'll find systems in the ePO tree by name, IP address, MAC address, user name, AgentGUID, or tag. I don't have access to this on my ePO server so I'd appreciate some help with this documentation bit.*

# Returns

Objects where the `EPOComputerProperties.ComputerName` matches ***any part*** of the supplied string.

`[PSCustomObject]` from the [Request](Request) method.

# Example

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

```powershell
$ePO.SystemFind($env:ComputerName)
```

If `$env:ComputerName` is `Comp001` then this will return ePO computers such as: `Comp001`, `Comp0010`, `MyComp001`, `MyComp0010`, etc.