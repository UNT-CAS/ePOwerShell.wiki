This method just simplifies calling of `system.find` via the [Request](Request) method. All other API methods use this method. Refer to [McAfee's Knowledge Center](https://kc.mcafee.com) for an [explanation of the ePO Web API and where to find Web API documentation](https://kc.mcafee.com/corporate/index?page=content&id=KB81322).

# Parameters

## AgentGUID

`[string]`: The Agent GUID of the computer that you're looking for. Evaluated with [-ilike](https://technet.microsoft.com/en-us/library/hh847759.aspx); so asterisks are wildcards.

Examples: `A1234567-B123-C123-D123-EF1234567890`, `A1234567-*`

***Note:*** *I'm not sure how useful a wildcard search is on the AgentGUID, but who am I to put limitation on you?*

# Returns

Only objects where the `EPOLeafNode.AgentGUID` ***matches*** the supplied string. This should only be one object unless you're using a wildcard.

`[PSCustomObject]` from the [Request](Request) method.

# Examples

See [Instantiation](Instantiation) to learn how to create the `$ePO` object.

## Without Wildcard

```powershell
$x86 = 'HKLM:\SOFTWARE\Network Associates\ePolicy Orchestrator\Agent'
$x64 = 'HKLM:\SOFTWARE\Wow6432Node\Network Associates\ePolicy Orchestrator\Agent'

if (Test-Path $x86) {
    $AgentGUID = (Get-ItemProperty $x86).AgentGUID
} elseif (Test-Path $x64) {
    $AgentGUID = (Get-ItemProperty $x64).AgentGUID
} else {
    Throw [System.Management.Automation.ItemNotFoundException] 'AgentGUID not found!'
}

$ePO.SystemFindAgentGUID($AgentGUID)
```

This will *only* return the computer object from the ePO API for the current computer.

## With Wildcard

```powershell
$ePO.SystemFindAgentGUID('A1234567-*')
```

Will return computers whose AgentGUID begins with `A1234567-`; like this: `A1234567-B123-C123-D123-EF1234567890`, `A1234567-BBBB-CCCC-DDDD-EF1234567890`, etc.