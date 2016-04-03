This method just simplifies calling of `core.help` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Returns

`[PSCustomObject]` from the [Request](Request) method.

# Example

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

```powershell
$ePO.CoreHelp()
```