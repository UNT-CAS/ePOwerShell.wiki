This method just simplifies calling of `system.find` via the [Request](Request) method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Returns

`[PSCustomObject]` from the [Request](Request) method.

# Example

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

```powershell
$ePO.SystemFind()
```