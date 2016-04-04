This method just simplifies calling of `system.find` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## Tag

`[string]`: The user name of the last user to use the computers that you're looking for. Evaluated with [-ilike](https://technet.microsoft.com/en-us/library/hh847759.aspx); so asterisks are wildcards.

Examples: `jdoe`, `LabUser*`

# Returns

Only objects where the `EPOComputerProperties.UserName` ***matches*** the supplied string. This may be more than one object; depending on your environment and usage of a wildcard.

`[PSCustomObject]` from the [Request](Request) method.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Without Wildcard

```powershell
$ePO.SystemFindUserName($env:UserName)
```

This will return the computer object from the ePO API for the current computer and any other computers where you were the last user to be logged in.

## With Wildcard

```powershell
$ePO.SystemFindUserName('LabUser*')
```