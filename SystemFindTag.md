This method just simplifies calling of `system.find` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## Tag

`[string]`: The ePO Tag assigned to computers that you're looking for. Evaluated with [-ilike](https://technet.microsoft.com/en-us/library/hh847759.aspx); so asterisks are wildcards.

Examples: `Workstation`, `MNE *`

# Returns

Only objects where the `EPOLeafNode.Tags` ***matches*** the supplied string. This will likely be more than one object; depending on your environment and usage of a wildcard.

`[PSCustomObject]` from the [Request](Request) method.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Without Wildcard

```powershell
$ePO.SystemFindTag('Workstation')
```

## With Wildcard

```powershell
$ePO.SystemFindTag('MNE *')
```