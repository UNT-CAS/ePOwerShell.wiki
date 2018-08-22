## Alias

`Find-ePOComputerSystem`

## Available Parameters

* AgentGuid
* ComputerName
* MACAddress
* IPAddress
* Tag
* Username
* All

## Process

1. Queries your ePO Server for a list of all computer systems
2. Populates an array with computer systems that match the required criteria
3. Returns the array of matching computer systems

## Examples

### Example 1 - Find computer based off of computer name

```powershell
PS> Find-ePOwerShellComputerSystem $env:ComputerName
```

### Example 2 - Find computer based off of Agent Guid

```powershell
PS> Find-ePOwerShellComputerSystem -AgentGuid 'b0b7c100-70d6-4798-9157-4c329bd9f345'
```

### Example 3 - Find computer based off of it's MAC Address

```powershell
PS> Find-ePOwerShellComputerSystem -MACAddress 'C5EB7FC87716`
```

### Example 4 - Find computer based off of it's IP Address

```powershell
PS> Find-ePOwerShellComputerSystem -IPAddress '192.168.1.52'
```

### Example 5 - Find computer based off of the tags applied to it

```powershell
PS> Find-ePOwerShellComputerSystem -Tag 'Workstation'
```

### Example 6 - Find computer based off the logged in username

```powershell
PS> Find-ePOwerShellComputerSystem -Username '$env:Username'
```

### Example 7 - Find all computers in ePO

```powershell
PS> Find-ePOwerShellComputerSystem -All
```