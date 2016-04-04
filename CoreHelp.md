This method just simplifies calling of `core.help` via the [Request](Request) method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

The results from this method call will vary depending on the permissions of the ePO account you are using. This is the definitive list of the access you have to your ePO server. Other *Core Methods* may not work if you're lacking permission to the API provider.

# Parameters

## Command

`[string]`: The command that you need help with.

# Returns

`[PSCustomObject]` from the [Request](Request) method.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Get All Commands

This will return only the commands that you have access to.

```powershell
$ePO.CoreHelp()
```

## Get Specific Command

```powershell
$ePO.CoreHelp('system.find')
```