This method just simplifies calling of `system.find` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## IP

`[string]`: The IP address of the computer that you're looking for. Evaluated with [-ilike](https://technet.microsoft.com/en-us/library/hh847759.aspx); so asterisks are wildcards.

Examples: `192.168.1.1`, `192.168.*`

# Returns

Only objects where the `EPOComputerProperties.IPAddress` ***matches*** the supplied string. This may be more than one object; depending on your environment.

`[PSCustomObject]` from the [Request](Request) method.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Without Wildcard

```powershell
$IPAddress = (Get-NetIPAddress -AddressFamily 'IPv4')[0].IPAddress
$ePO.SystemFindComputerName($IPAddress)
```

This will *only* return ePO computers with that *exact IP address*.

## With Wildcard

```powershell
$ePO.SystemFindComputerName('192.168.*')
```

Will return computers with `192.168` in the first two octets; like this: `192.168.1.1`, `192.168.154.1`, `192.168.67.254`, `192.168.254.254`, etc.