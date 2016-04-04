This method just simplifies calling of `system.find` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## MAC

`[string]`: The MAC address of the computer that you're looking for. Evaluated with [-ilike](https://technet.microsoft.com/en-us/library/hh847759.aspx); so asterisks are wildcards.

The MAC Address in ePO doesn't contain any symbols. This method will strip out anything that doesn't belong before submitting it to the ePO API. *You're welcome!*

Examples: `A1B2C3D4E5F6`, `A1:B2:C3:D4:E5:F6`, `A1-B2-C3-D4-E5-F6`, `A1B2C3*`, `A1:B2:C3:*`, `A1-B2-C3:*`

# Returns

Only objects where the `EPOComputerProperties.NetAddress` ***matches*** the supplied string. This may be more than one object; depending on your environment and usage of a wildcard.

`[PSCustomObject]` from the [Request](Request) method.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Without Wildcard

```powershell
$MacAddress= (Get-NetAdapter)[0].MacAddress
$ePO.SystemFindMAC($MacAddress)
```

This will *only* return computer object from the ePO API for the current computer.

## With Wildcard

```powershell
$ePO.SystemFindMAC('B4:AE:2B:*')
```

Will return computers with a network card [manufactured by Microsoft](http://www.macvendorlookup.com/search/B4:AE:2B); like this: `B4:AE:2B:00:00:00`, `B4:AE:2B:D4:E5:F6`, `B4:AE:2B:4D:5E:6F`, `B4:AE:2B:FF:FF:FF`, etc.